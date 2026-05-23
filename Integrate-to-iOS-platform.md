
# New method

1. retrieve tunFD

```ObjC
// #import <ifaddrs.h>
// #import <net/if.h>
// #import <netdb.h>

- (int32_t)getTunFileDescriptorForAddress:(NSString*)address {
    if (@available(iOS 15.0, *)) {
        NSString* targetInterfaceName = [[self class] getInterfaceNameForAddress:address];

        NSString* msg = [NSString stringWithFormat:@"Looking for fd for interface: %@", targetInterfaceName];
        [self postWormholeMessage:msg verbose:OverTlsVerbosity_Info];

        char buf[IFNAMSIZ] = { 0 };
        const char* utunPrefix = "utun";

        for (int32_t fd = 0; fd <= 1024; fd++) {
            socklen_t len = (socklen_t)sizeof(buf);
            if (getsockopt(fd, 2, 2, buf, &len) == 0) {
                if (targetInterfaceName) {
                    if ([targetInterfaceName isEqualToString:[NSString stringWithUTF8String:buf]]) {
                        return fd;
                    }
                } else if (strncmp(buf, utunPrefix, 4) == 0) {
                    return fd;
                }
            }
        }
        return -1;
    }

    return [[self.packetFlow valueForKeyPath:@"socket.fileDescriptor"] intValue];
}

+ (NSString*)getInterfaceNameForAddress:(NSString*)address {
    struct ifaddrs* ifaddr = NULL;
    if (getifaddrs(&ifaddr) != 0) {
        NSLog(@"PacketTunnelProvider: getifaddrs failed");
        return nil;
    }

    struct ifaddrs* ptr = ifaddr;
    while (ptr != NULL) {
        struct ifaddrs interface = *ptr;
        ptr = interface.ifa_next;

        if (interface.ifa_addr == NULL) {
            continue;
        }

        sa_family_t addrFamily = interface.ifa_addr->sa_family;
        if (addrFamily == AF_INET || addrFamily == AF_INET6) {
            char hostname[NI_MAXHOST] = { 0 };
            socklen_t len = (socklen_t)interface.ifa_addr->sa_len;
            if (getnameinfo(interface.ifa_addr, len, hostname, (socklen_t)sizeof(hostname), NULL, 0, NI_NUMERICHOST) == 0) {
                NSString* ipString = [NSString stringWithUTF8String:hostname];
                if ([ipString isEqualToString:address]) {
                    NSString* interfaceName = [NSString stringWithUTF8String:interface.ifa_name];
                    freeifaddrs(ifaddr);
                    return interfaceName;
                }
            }
        }
    }

    freeifaddrs(ifaddr);
    return nil;
}
```

2. use the tunFD from `getTunFileDescriptorForAddress`
```ObjC
- (void)startTunnelWithOptions:(NSDictionary*)options completionHandler:(void (^)(NSError*))completionHandler {
    // ......

    tun2proxy_set_traffic_status_callback(2, tun2proxy_traffic_cb, (__bridge void*)self);

    // The final configuration is fixed here, and start reading and writing data from the tunnel
    __weak typeof(self) weakSelf = self;
    [self doSetupTunnel:^(NSError* _Nullable error) {
        if (error) {
            completionHandler(error);
            return;
        }
        __strong typeof(self) strongSelf = weakSelf;

        int32_t tunFd = [strongSelf getTunFileDescriptorForAddress:kTunnelIPv4];
        NSString* msg = [NSString stringWithFormat:@"tun2proxy File Descriptor: %d", tunFd];
        [strongSelf postWormholeMessage:msg verbose:Tun2proxyVerbosity_Warn];

        // Start tun2proxy, it's a TUN server
        dispatch_async(queue, ^{
            NSString* url = [NSString stringWithFormat:@"socks5://%@", @"127.0.0.1:1080"];
            // tunFd will be owned by tun2proxy
            // use OverTcp strategy to avoid the error: "Can't assign requested address", it's only occurred on iOS
            const char* dns = "over-tcp";
            const char* v_str = "trace";
            NSString* cli_args = [NSString stringWithFormat:@"t2p -s -p %@ --tun-fd %d -d %s -v %s", url, tunFd, dns, v_str];
            // Whether exists packet information in packet from TUN device
            bool packet_information = true;
            int res = tun2proxy_run_with_cli_args(cli_args.UTF8String, kTunnelMTU, packet_information);
            if (0 != res) {
                NSString* msg = [NSString stringWithFormat:@"tun2proxy_with_fd_run error: %d", res];
                [strongSelf postWormholeMessage:msg verbose:Tun2proxyVerbosity_Error];
                exit(-4);
            }
        });

        dispatch_time_t popTime = dispatch_time(DISPATCH_TIME_NOW, (int64_t)(0.5 * NSEC_PER_SEC));
        dispatch_after(popTime, dispatch_get_main_queue(), ^(void) { completionHandler(nil); });
    }];
}
```


# Old method

[This issue](https://github.com/tun2proxy/tun2proxy/issues/157) explains the design logic of the code.
And [this issue](https://github.com/tun2proxy/tun2proxy/issues/117) give some demonstration code.

Sample code.
```Objc
- (void)startTunnelWithOptions:(NSDictionary*)options completionHandler:(void (^)(NSError*))completionHandler {
    // ......
    tun2proxy_set_traffic_status_callback(2, tun2proxy_traffic_cb, (__bridge void*)self);
    int sv[2]; // the pair of socket descriptors
    if (socketpair(AF_UNIX, SOCK_STREAM, 0, sv) != 0) {
        NSDictionary* info = @{ NSLocalizedDescriptionKey : [NSString stringWithUTF8String:strerror(errno)] };
        completionHandler([NSError errorWithDomain:bundleIdentifier code:1 userInfo:info]);
        return;
    }
    _read_write_fd = sv[0];
    int tunFd = sv[1];

    // Start tun2proxy, it's a TUN server
    dispatch_async(queue, ^{
        NSString* url = [NSString stringWithFormat:@"socks5://%@", socks5_server];
        // tunFd will be owned by tun2proxy
        // use OverTcp strategy to avoid the error: "Can't assign requested address", it's only occurred on iOS
        const char* dns = "over-tcp";
        const char* v_str = verbose_string(verbose);
        NSString* cli_args = [NSString stringWithFormat:@"t2p -s -p %@ --tun-fd %d -d %s -v %s", url, tunFd, dns, v_str];
        // Whether exists packet information in packet from TUN device
        bool packet_information = false;
        int res = tun2proxy_run_with_cli_args(cli_args.UTF8String, kTunnelMTU, packet_information);
        if (0 != res) {
            NSString* msg = [NSString stringWithFormat:@"tun2proxy_with_fd_run error: %d", res];
            [self postWormholeMessage:msg verbose:Tun2proxyVerbosity_Error];
            exit(-4);
        }
    });

    _readQueue = dispatch_queue_create("readQueue", DISPATCH_QUEUE_SERIAL);
    _writeQueue = dispatch_queue_create("writeQueue", DISPATCH_QUEUE_SERIAL);
    _shouldStop = NO;

    // The final configuration is fixed here, and start reading and writing data from the tunnel
    __weak typeof(self) weakSelf = self;
    [self doSetupTunnel:^(NSError* _Nullable error) {
        if (error) {
            completionHandler(error);
            return;
        }
        __strong typeof(self) strongSelf = weakSelf;
        dispatch_async(strongSelf->_readQueue, ^{ [weakSelf readingPacketFlow]; });
        dispatch_async(strongSelf->_writeQueue, ^{ [weakSelf writingPacketFlow]; });

        [strongSelf addObserver:strongSelf forKeyPath:@"defaultPath" options:NSKeyValueObservingOptionInitial context:nil];

        dispatch_time_t popTime = dispatch_time(DISPATCH_TIME_NOW, (int64_t)(0.5 * NSEC_PER_SEC));
        dispatch_after(popTime, dispatch_get_main_queue(), ^(void) { completionHandler(nil); });
    }];
}

- (void)readingPacketFlow {
    if (_shouldStop) {
        return;
    }
    [self.packetFlow readPacketsWithCompletionHandler:^(NSArray<NSData*>* packets, NSArray<NSNumber*>* protocols) {
        for (NSData* packet in packets) {
            write(self->_read_write_fd, packet.bytes, packet.length);
        }
        dispatch_async(self->_readQueue, ^{ [self readingPacketFlow]; });
    }];
}

/*
Internet Protocol Header
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |Type of Service|          Total Length         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         ......                                                |
*/
- (void)writingPacketFlow {
    if (_shouldStop) {
        return;
    }
    static size_t MAX_PACKET_SIZE = 65535;
    uint8_t* buffer = (uint8_t*)malloc(MAX_PACKET_SIZE);
    if (buffer == NULL) {
        return;
    }
    NSString* msg = nil;
    do {
        ssize_t len = read(self->_read_write_fd, buffer, 4);
        if (len != 4) {
            if (len < 0) {
                msg = [NSString stringWithFormat:@"Read error: %s", strerror(errno)];
            } else {
                msg = [NSString stringWithFormat:@"Read 4 bytes header failed: %ld", len];
            }
            break;
        }
        uint8_t version = (buffer[0] >> 4) & 0x0F;
        uint16_t totalLength = (((uint16_t)buffer[2]) << 8) | (uint16_t)buffer[3];
        if ((version != 4 && version != 6) || totalLength < 20) {
            msg = [NSString stringWithFormat:@"Unknown protocol version: %ld, totalLength: %ld", (long)version, (long)totalLength];
            break;
        }
        ssize_t len2 = read(self->_read_write_fd, buffer + 4, totalLength - 4);
        if (len2 != totalLength - 4) {
            if (len2 < 0) {
                msg = [NSString stringWithFormat:@"Read totalLength %ld bytes failed: %s", (long)(totalLength), strerror(errno)];
            } else {
                msg = [NSString stringWithFormat:@"Packet len: %ld, but totalLength: %d", (long)(len2 + 4), totalLength];
            }
            break;
        }

        NSData* packet = [NSData dataWithBytes:buffer length:totalLength];

        if (version == 4) {
            [self.packetFlow writePackets:@[ packet ] withProtocols:@[ @(AF_INET) ]];
        } else if (version == 6) {
            [self.packetFlow writePackets:@[ packet ] withProtocols:@[ @(AF_INET6) ]];
        }
    } while (0);
    free(buffer);
    if (msg) {
        [self postWormholeMessage:msg verbose:OverTlsVerbosity_Error];
    }
    dispatch_async(_writeQueue, ^{ [self writingPacketFlow]; });
}

void tun2proxy_traffic_cb(const struct Tun2proxyTrafficStatus* status, void* ctx) {
    __typeof(PacketTunnelProvider)* selfInCb = (__bridge __typeof(PacketTunnelProvider)*)ctx;
    NSString* msg = [NSString stringWithFormat:@"tun2proxy Traffic: ▲ %llu : ▼ %llu", status->tx, status->rx];
    [selfInCb postWormholeMessage:msg verbose:OverTlsVerbosity_Debug];
}

- (void)stopTunnelWithReason:(NEProviderStopReason)reason completionHandler:(void (^)(void))completionHandler {
    tun2proxy_stop();
    // ...
    _shouldStop = YES;
}

const char* verbose_string(enum OverTlsVerbosity v) {
    switch (v) {
    case OverTlsVerbosity_Off:
        return "off";
    case OverTlsVerbosity_Error:
        return "error";
    case OverTlsVerbosity_Warn:
        return "warn";
    case OverTlsVerbosity_Info:
        return "info";
    case OverTlsVerbosity_Debug:
        return "debug";
    case OverTlsVerbosity_Trace:
        return "trace";
    default:
        return "unknown";
    }
}

```

Proxy settings
```ObjC
- (void)doSetupTunnel:(void (^)(NSError* _Nullable error))completionHandler {
    NSArray<NSString*>* dnsList = [self collectDnsServers];
    NEPacketTunnelNetworkSettings* settings = [[self class] createNetworkSettings:_httpProxyPort mtu:kTunnelMTU dnsList:dnsList];
    [self setTunnelNetworkSettings:settings
                 completionHandler:^(NSError* _Nullable error) {
                     if (completionHandler) {
                         completionHandler(error);
                     }
                 }];
}

+ (NEPacketTunnelNetworkSettings*)createNetworkSettings:(NSInteger)httpProxyPort
                                                    mtu:(NSInteger)mtu
                                                dnsList:(NSArray<NSString*>*)dnsList {
    static NSString* const kLocalHost = @"127.0.0.1";
    NEPacketTunnelNetworkSettings* settings = [[NEPacketTunnelNetworkSettings alloc] initWithTunnelRemoteAddress:@"192.0.2.2"];

    NEIPv4Settings* ipv4Settings = [[NEIPv4Settings alloc] initWithAddresses:@[ @"192.0.2.1" ] subnetMasks:@[ @"255.255.255.0" ]];
    ipv4Settings.includedRoutes = @[ [NEIPv4Route defaultRoute] ];
    settings.IPv4Settings = ipv4Settings;

    NEIPv6Settings* ipv6Settings = [[NEIPv6Settings alloc] initWithAddresses:@[ @"2001:db8::" ] networkPrefixLengths:@[ @32 ]];
    NEIPv6Route* route = [[NEIPv6Route alloc] initWithDestinationAddress:@"::" networkPrefixLength:@1];
    NEIPv6Route* route1 = [[NEIPv6Route alloc] initWithDestinationAddress:@"8000::" networkPrefixLength:@1];
    ipv6Settings.includedRoutes = @[ route, route1 ];
    settings.IPv6Settings = ipv6Settings;

    settings.MTU = @(mtu);

    NEProxySettings* proxySettings = [[NEProxySettings alloc] init];
    proxySettings.HTTPEnabled = YES;
    proxySettings.HTTPServer = [[NEProxyServer alloc] initWithAddress:kLocalHost port:httpProxyPort];
    proxySettings.HTTPSEnabled = YES;
    proxySettings.HTTPSServer = [[NEProxyServer alloc] initWithAddress:kLocalHost port:httpProxyPort];
    proxySettings.excludeSimpleHostnames = YES;
    settings.proxySettings = proxySettings;

    NEDNSSettings* dnsSettings = [[NEDNSSettings alloc] initWithServers:dnsList];
    dnsSettings.matchDomains = @[ @"" ];
    settings.DNSSettings = dnsSettings;

    return settings;
}

- (NSArray<NSString*>*)collectDnsServers {
    NSArray* sysDns = [[self class] systemDnsListWithPort:NO][@"IPv4"];
    NSMutableArray* dnsServers = [NSMutableArray array];
    [dnsServers addObject:@"127.0.0.1"];                          // localhost to forward DNS queries to dns2socks
    [dnsServers addObjectsFromArray:@[ @"8.8.8.8", @"8.8.4.4" ]]; // Google DNS
    [dnsServers addObjectsFromArray:sysDns];                      // system DNS
    return dnsServers;
}

+ (NSDictionary*)systemDnsListWithPort:(BOOL)withPort {
    NSMutableArray* dnsListIPV4 = [NSMutableArray array];
    NSMutableArray* dnsListIPV6 = [NSMutableArray array];
    res_state res = malloc(sizeof(struct __res_state));
    int result = res_ninit(res);
    if (result == 0) {
        int capacity = res->nscount * sizeof(union res_sockaddr_union);
        union res_sockaddr_union* addrUnion = malloc(capacity);
        res_getservers(res, addrUnion, res->nscount);
        for (int i = 0; i < res->nscount; i++) {
            if (addrUnion[i].sin.sin_family == AF_INET) {
                char ip[INET_ADDRSTRLEN];
                const char* ipStr = inet_ntop(AF_INET, &(addrUnion[i].sin.sin_addr), ip, INET_ADDRSTRLEN);
                NSString* ipStringObject = ipStr ? [NSString stringWithUTF8String:ipStr] : nil;
                if (ipStringObject) {
                    if (withPort) {
                        int port = ntohs(addrUnion[i].sin.sin_port);
                        ipStringObject = [ipStringObject stringByAppendingFormat:@":%d", port];
                    }
                    [dnsListIPV4 addObject:ipStringObject];
                }
            } else if (addrUnion[i].sin6.sin6_family == AF_INET6) {
                char ip[INET6_ADDRSTRLEN];
                const char* ipStr = inet_ntop(AF_INET6, &(addrUnion[i].sin6.sin6_addr), ip, INET6_ADDRSTRLEN);
                NSString* ipStringObject = ipStr ? [NSString stringWithUTF8String:ipStr] : nil;
                if (ipStringObject) {
                    if (withPort) {
                        int port = ntohs(addrUnion[i].sin6.sin6_port);
                        ipStringObject = [NSString stringWithFormat:@"[%@]:%d", ipStringObject, port];
                    }
                    [dnsListIPV6 addObject:ipStringObject];
                }
            }
        }
        free(addrUnion);
        res_ndestroy(res);
    }
    free(res);
    return @{ @"IPv4" : dnsListIPV4, @"IPv6" : dnsListIPV6 };
}
```
