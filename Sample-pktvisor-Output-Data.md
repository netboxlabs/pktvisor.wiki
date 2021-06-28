
This page contains samples of data as it comes out of the pktvisor agent. You can find OpenAPI documentation [here](http://pktvisor.com/docs/api). There is also a list of [Current Metrics](Current-Metrics).

## 1 Hour (60 1 Minute) JSON (pktvisor version 3.2.1)

https://github.com/ns1labs/pktvisor-website/raw/main/samples/pktvisor-data-sample-3.2.1.tar.gz


## 1 Minute JSON (pktvisor version 3.2.1)
`http://localhost:10853/api/v1/metrics/bucket/1`
```json
{
  "1m": {
    "dns": {
      "cardinality": {
        "qname": 6
      },
      "period": {
        "length": 60,
        "start_ts": 1624888107
      },
      "rates": {
        "total": {
          "p50": 0,
          "p90": 0,
          "p95": 2,
          "p99": 6
        }
      },
      "top_nxdomain": [],
      "top_qname2": [
        {
          "estimate": 8,
          "name": ".google.com"
        },
        {
          "estimate": 4,
          "name": ".akamaiedge.net"
        },
        {
          "estimate": 2,
          "name": ".akamai.net"
        },
        {
          "estimate": 2,
          "name": ".akadns.net"
        }
      ],
      "top_qname3": [
        {
          "estimate": 6,
          "name": ".l.google.com"
        },
        {
          "estimate": 2,
          "name": ".g.akamaiedge.net"
        },
        {
          "estimate": 2,
          "name": ".dsce9.akamaiedge.net"
        },
        {
          "estimate": 2,
          "name": ".com.akadns.net"
        },
        {
          "estimate": 2,
          "name": "play.google.com"
        },
        {
          "estimate": 2,
          "name": ".w10.akamai.net"
        }
      ],
      "top_qtype": [
        {
          "estimate": 10,
          "name": "A"
        },
        {
          "estimate": 6,
          "name": "HTTPS"
        }
      ],
      "top_rcode": [
        {
          "estimate": 8,
          "name": "NOERROR"
        }
      ],
      "top_refused": [],
      "top_srvfail": [],
      "top_udp_ports": [
        {
          "estimate": 2,
          "name": "39783"
        },
        {
          "estimate": 2,
          "name": "62267"
        },
        {
          "estimate": 2,
          "name": "28914"
        },
        {
          "estimate": 2,
          "name": "12376"
        },
        {
          "estimate": 2,
          "name": "48547"
        },
        {
          "estimate": 2,
          "name": "48864"
        },
        {
          "estimate": 2,
          "name": "8050"
        },
        {
          "estimate": 2,
          "name": "39344"
        }
      ],
      "wire_packets": {
        "deep_samples": 16,
        "ipv4": 16,
        "ipv6": 0,
        "noerror": 8,
        "nxdomain": 0,
        "queries": 8,
        "refused": 0,
        "replies": 8,
        "srvfail": 0,
        "tcp": 0,
        "total": 16,
        "udp": 16
      },
      "xact": {
        "counts": {
          "timed_out": 0,
          "total": 8
        },
        "in": {
          "top_slow": [],
          "total": 0
        },
        "out": {
          "quantiles_us": {
            "p50": 19434,
            "p90": 26178,
            "p95": 26178,
            "p99": 26178
          },
          "top_slow": [],
          "total": 8
        }
      }
    },
    "packets": {
      "cardinality": {
        "dst_ips_out": 41,
        "src_ips_in": 43
      },
      "deep_samples": 3139,
      "in": 1422,
      "ipv4": 2506,
      "ipv6": 0,
      "other_l4": 637,
      "out": 1083,
      "period": {
        "length": 60,
        "start_ts": 1624888107
      },
      "rates": {
        "pps_in": {
          "p50": 12,
          "p90": 46,
          "p95": 151,
          "p99": 202
        },
        "pps_out": {
          "p50": 12,
          "p90": 41,
          "p95": 45,
          "p99": 98
        },
        "pps_total": {
          "p50": 32,
          "p90": 94,
          "p95": 205,
          "p99": 299
        }
      },
      "tcp": 549,
      "top_ASN": [
        {
          "estimate": 996,
          "name": "36236/NETACTUATE"
        },
        {
          "estimate": 636,
          "name": "6128/CABLE-NET-1"
        },
        {
          "estimate": 272,
          "name": "15169/GOOGLE"
        },
        {
          "estimate": 186,
          "name": "60068/Datacamp Limited"
        },
        {
          "estimate": 135,
          "name": "16625/AKAMAI-AS"
        },
        {
          "estimate": 88,
          "name": "14618/AMAZON-AES"
        },
        {
          "estimate": 63,
          "name": "19551/INCAPSULA"
        },
        {
          "estimate": 27,
          "name": "6461/ZAYO-6461"
        },
        {
          "estimate": 24,
          "name": "6185/APPLE-AUSTIN"
        },
        {
          "estimate": 21,
          "name": "714/APPLE-ENGINEERING"
        }
      ],
      "top_geoLoc": [
        {
          "estimate": 996,
          "name": "AS/Hong Kong/HCW/Central"
        },
        {
          "estimate": 636,
          "name": "NA/United States/TX/Austin"
        },
        {
          "estimate": 528,
          "name": "NA/United States"
        },
        {
          "estimate": 186,
          "name": "EU/Czechia/10/Prague"
        },
        {
          "estimate": 88,
          "name": "NA/United States/VA/Ashburn"
        },
        {
          "estimate": 36,
          "name": "NA/United States/NY/New York"
        },
        {
          "estimate": 10,
          "name": "NA/United States/VA"
        },
        {
          "estimate": 8,
          "name": "NA/United States/CA/Mountain View"
        },
        {
          "estimate": 4,
          "name": "NA/United States/FL"
        },
        {
          "estimate": 4,
          "name": "NA/United States/CA"
        }
      ],
      "top_ipv4": [
        {
          "estimate": 996,
          "name": "103.6.85.201"
        },
        {
          "estimate": 636,
          "name": "104.123.64.200"
        },
        {
          "estimate": 186,
          "name": "89.187.189.231"
        },
        {
          "estimate": 111,
          "name": "23.43.252.68"
        },
        {
          "estimate": 85,
          "name": "34.102.140.197"
        },
        {
          "estimate": 81,
          "name": "172.217.3.106"
        },
        {
          "estimate": 63,
          "name": "199.83.128.57"
        },
        {
          "estimate": 46,
          "name": "142.250.176.206"
        },
        {
          "estimate": 40,
          "name": "3.82.33.168"
        },
        {
          "estimate": 29,
          "name": "54.87.197.95"
        }
      ],
      "top_ipv6": [],
      "total": 3139,
      "udp": 1953
    },
    "pcap": {
      "if_drops": 0,
      "os_drops": 0,
      "period": {
        "length": 60,
        "start_ts": 1624888107
      },
      "tcp_reassembly_errors": 29
    },
    "period": {
      "length": 60,
      "start_ts": 1624888107
    }
  }
}
```

## 1 Minute Prometheus (pktvisor version 3.2.1)
`http://localhost:10853/metrics`
```
# HELP dns_rates_total Rate of all DNS wire packets (combined ingress and egress) per second
# TYPE dns_rates_total summary
dns_rates_total{instance="gw",quantile="0.5"} 0
dns_rates_total{instance="gw",quantile="0.9"} 2
dns_rates_total{instance="gw",quantile="0.95"} 4
dns_rates_total{instance="gw",quantile="0.99"} 14
dns_rates_total_sum{instance="gw"} 14
dns_rates_total_count{instance="gw"} 60
# HELP dns_wire_packets_total Total DNS wire packets
# TYPE dns_wire_packets_total gauge
dns_wire_packets_total{instance="gw"} 40
# HELP dns_wire_packets_deep_samples Total DNS wire packets that were sampled for deep inspection
# TYPE dns_wire_packets_deep_samples gauge
dns_wire_packets_deep_samples{instance="gw"} 40
# HELP dns_wire_packets_queries Total DNS wire packets flagged as query (ingress and egress)
# TYPE dns_wire_packets_queries gauge
dns_wire_packets_queries{instance="gw"} 20
# HELP dns_wire_packets_replies Total DNS wire packets flagged as reply (ingress and egress)
# TYPE dns_wire_packets_replies gauge
dns_wire_packets_replies{instance="gw"} 20
# HELP dns_wire_packets_tcp Total DNS wire packets received over TCP (ingress and egress)
# TYPE dns_wire_packets_tcp gauge
dns_wire_packets_tcp{instance="gw"} 0
# HELP dns_wire_packets_udp Total DNS wire packets received over UDP (ingress and egress)
# TYPE dns_wire_packets_udp gauge
dns_wire_packets_udp{instance="gw"} 40
# HELP dns_wire_packets_ipv4 Total DNS wire packets received over IPv4 (ingress and egress)
# TYPE dns_wire_packets_ipv4 gauge
dns_wire_packets_ipv4{instance="gw"} 40
# HELP dns_wire_packets_ipv6 Total DNS wire packets received over IPv6 (ingress and egress)
# TYPE dns_wire_packets_ipv6 gauge
dns_wire_packets_ipv6{instance="gw"} 0
# HELP dns_wire_packets_nxdomain Total DNS wire packets flagged as reply with return code NXDOMAIN (ingress and egress)
# TYPE dns_wire_packets_nxdomain gauge
dns_wire_packets_nxdomain{instance="gw"} 0
# HELP dns_wire_packets_refused Total DNS wire packets flagged as reply with return code REFUSED (ingress and egress)
# TYPE dns_wire_packets_refused gauge
dns_wire_packets_refused{instance="gw"} 0
# HELP dns_wire_packets_srvfail Total DNS wire packets flagged as reply with return code SRVFAIL (ingress and egress)
# TYPE dns_wire_packets_srvfail gauge
dns_wire_packets_srvfail{instance="gw"} 0
# HELP dns_wire_packets_noerror Total DNS wire packets flagged as reply with return code NOERROR (ingress and egress)
# TYPE dns_wire_packets_noerror gauge
dns_wire_packets_noerror{instance="gw"} 20
# HELP dns_cardinality_qname Cardinality of unique QNAMES, both ingress and egress
# TYPE dns_cardinality_qname gauge
dns_cardinality_qname{instance="gw"} 16
# HELP dns_xact_counts_total Total DNS transactions (query/reply pairs)
# TYPE dns_xact_counts_total gauge
dns_xact_counts_total{instance="gw"} 20
# HELP dns_xact_counts_timed_out Total number of DNS transactions that timed out
# TYPE dns_xact_counts_timed_out gauge
dns_xact_counts_timed_out{instance="gw"} 0
# HELP dns_xact_in_total Total ingress DNS transactions (host is server)
# TYPE dns_xact_in_total gauge
dns_xact_in_total{instance="gw"} 0
# HELP dns_xact_out_quantiles_us Quantiles of transaction timing (query/reply pairs) when host is client, in microseconds
# TYPE dns_xact_out_quantiles_us summary
dns_xact_out_quantiles_us{instance="gw",quantile="0.5"} 13180
dns_xact_out_quantiles_us{instance="gw",quantile="0.9"} 119702
dns_xact_out_quantiles_us{instance="gw",quantile="0.95"} 123377
dns_xact_out_quantiles_us{instance="gw",quantile="0.99"} 123377
dns_xact_out_quantiles_us_sum{instance="gw"} 123377
dns_xact_out_quantiles_us_count{instance="gw"} 20
# HELP dns_xact_out_total Total egress DNS transactions (host is client)
# TYPE dns_xact_out_total gauge
dns_xact_out_total{instance="gw"} 20
# HELP dns_xact_out_top_slow Top QNAMES in transactions where host is the client and transaction speed is slower than p90
# TYPE dns_xact_out_top_slow gauge
dns_xact_out_top_slow{instance="gw",name="gs.apple.com.akadns.net"} 1
# HELP dns_xact_out_top_slow Top QNAMES in transactions where host is the client and transaction speed is slower than p90
# TYPE dns_xact_out_top_slow gauge
dns_xact_out_top_slow{instance="gw",name="us-sandbox-courier-4.push-apple.com.akadns.net"} 1
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="51837"} 2
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="35247"} 2
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="46746"} 2
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="38741"} 2
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="56148"} 2
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="8040"} 2
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="28223"} 2
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="33668"} 2
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="17379"} 2
# HELP dns_top_udp_ports Top UDP source port on the query side of a transaction
# TYPE dns_top_udp_ports gauge
dns_top_udp_ports{instance="gw",name="54549"} 2
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name=".aaplimg.com"} 10
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name=".akadns.net"} 10
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name=".mozek.us"} 4
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name=".apple.com"} 4
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name=".akamai.net"} 2
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name=".akamaiedge.net"} 2
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name=".apple-dns.net"} 2
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name=".googleapis.com"} 2
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name=".ghostery.com"} 2
# HELP dns_top_qname2 Top QNAMES, aggregated at a depth of two labels
# TYPE dns_top_qname2 gauge
dns_top_qname2{instance="gw",name="slackb.com"} 2
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name=".com.akadns.net"} 10
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name=".v.aaplimg.com"} 8
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name="cz2.mozek.us"} 4
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name=".smoot.apple.com"} 2
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name=".dscx.akamaiedge.net"} 2
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name=".w10.akamai.net"} 2
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name=".fe.apple-dns.net"} 2
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name="clientservices.googleapis.com"} 2
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name="gs.apple.com"} 2
# HELP dns_top_qname3 Top QNAMES, aggregated at a depth of three labels
# TYPE dns_top_qname3 gauge
dns_top_qname3{instance="gw",name="cdn2.ghostery.com"} 2
# HELP dns_top_rcode Top result codes
# TYPE dns_top_rcode gauge
dns_top_rcode{instance="gw",name="NOERROR"} 20
# HELP dns_top_qtype Top query types
# TYPE dns_top_qtype gauge
dns_top_qtype{instance="gw",name="A"} 30
# HELP dns_top_qtype Top query types
# TYPE dns_top_qtype gauge
dns_top_qtype{instance="gw",name="HTTPS"} 8
# HELP dns_top_qtype Top query types
# TYPE dns_top_qtype gauge
dns_top_qtype{instance="gw",name="AAAA"} 2
# HELP packets_rates_pps_in Rate of ingress in packets per second
# TYPE packets_rates_pps_in summary
packets_rates_pps_in{instance="gw",quantile="0.5"} 8
packets_rates_pps_in{instance="gw",quantile="0.9"} 54
packets_rates_pps_in{instance="gw",quantile="0.95"} 99
packets_rates_pps_in{instance="gw",quantile="0.99"} 217
packets_rates_pps_in_sum{instance="gw"} 217
packets_rates_pps_in_count{instance="gw"} 59
# HELP packets_rates_pps_out Rate of egress in packets per second
# TYPE packets_rates_pps_out summary
packets_rates_pps_out{instance="gw",quantile="0.5"} 10
packets_rates_pps_out{instance="gw",quantile="0.9"} 36
packets_rates_pps_out{instance="gw",quantile="0.95"} 57
packets_rates_pps_out{instance="gw",quantile="0.99"} 86
packets_rates_pps_out_sum{instance="gw"} 86
packets_rates_pps_out_count{instance="gw"} 59
# HELP packets_rates_pps_total Rate of all packets (combined ingress and egress) in packets per second
# TYPE packets_rates_pps_total summary
packets_rates_pps_total{instance="gw",quantile="0.5"} 23
packets_rates_pps_total{instance="gw",quantile="0.9"} 115
packets_rates_pps_total{instance="gw",quantile="0.95"} 159
packets_rates_pps_total{instance="gw",quantile="0.99"} 281
packets_rates_pps_total_sum{instance="gw"} 281
packets_rates_pps_total_count{instance="gw"} 59
# HELP packets_total Total packets processed
# TYPE packets_total gauge
packets_total{instance="gw"} 2543
# HELP packets_deep_samples Total packets that were sampled for deep inspection
# TYPE packets_deep_samples gauge
packets_deep_samples{instance="gw"} 2543
# HELP packets_udp Count of UDP packets
# TYPE packets_udp gauge
packets_udp{instance="gw"} 996
# HELP packets_tcp Count of TCP packets
# TYPE packets_tcp gauge
packets_tcp{instance="gw"} 1123
# HELP packets_other_l4 Count of packets which are not UDP or TCP
# TYPE packets_other_l4 gauge
packets_other_l4{instance="gw"} 424
# HELP packets_ipv4 Count of IPv4 packets
# TYPE packets_ipv4 gauge
packets_ipv4{instance="gw"} 2123
# HELP packets_ipv6 Count of IPv6 packets
# TYPE packets_ipv6 gauge
packets_ipv6{instance="gw"} 0
# HELP packets_in Count of total ingress packets
# TYPE packets_in gauge
packets_in{instance="gw"} 1207
# HELP packets_out Count of total egress packets
# TYPE packets_out gauge
packets_out{instance="gw"} 916
# HELP packets_cardinality_src_ips_in Source IP cardinality
# TYPE packets_cardinality_src_ips_in gauge
packets_cardinality_src_ips_in{instance="gw"} 84
# HELP packets_cardinality_dst_ips_out Destination IP cardinality
# TYPE packets_cardinality_dst_ips_out gauge
packets_cardinality_dst_ips_out{instance="gw"} 81
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="104.123.64.200"} 546
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="54.164.13.198"} 269
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="199.83.128.57"} 235
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="89.187.189.231"} 144
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="34.102.140.197"} 81
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="142.250.72.106"} 78
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="142.250.72.110"} 77
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="100.22.10.168"} 62
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="142.250.64.67"} 53
# HELP packets_top_ipv4 Top IPv4 IP addresses
# TYPE packets_top_ipv4 gauge
packets_top_ipv4{instance="gw",name="3.82.33.168"} 38
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="NA/United States"} 796
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="NA/United States/TX/Austin"} 546
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="NA/United States/VA/Ashburn"} 406
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="EU/Czechia/10/Prague"} 144
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="NA/United States/OR/Boardman"} 65
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="NA/United States/OH/Columbus"} 45
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="NA/United States/VA"} 30
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="NA/United States/CA/San Francisco"} 26
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="NA/United States/NY/New York"} 18
# HELP packets_top_geoLoc Top GeoIP locations
# TYPE packets_top_geoLoc gauge
packets_top_geoLoc{instance="gw",name="EU/Czechia"} 14
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="6128/CABLE-NET-1"} 546
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="15169/GOOGLE"} 479
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="14618/AMAZON-AES"} 406
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="19551/INCAPSULA"} 235
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="16509/AMAZON-02"} 178
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="60068/Datacamp Limited"} 144
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="133530/ATLASSIAN PTY LTD"} 26
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="714/APPLE-ENGINEERING"} 20
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="Unknown"} 15
# HELP packets_top_ASN Top ASNs by IP
# TYPE packets_top_ASN gauge
packets_top_ASN{instance="gw",name="11403/NYINTERNET"} 12
# HELP pcap_tcp_reassembly_errors Count of TCP reassembly errors
# TYPE pcap_tcp_reassembly_errors gauge
pcap_tcp_reassembly_errors{instance="gw"} 0
# HELP pcap_os_drops Count of packets dropped by the operating system (if supported)
# TYPE pcap_os_drops gauge
pcap_os_drops{instance="gw"} 0
# HELP pcap_if_drops Count of packets dropped by the interface (if supported)
# TYPE pcap_if_drops gauge
pcap_if_drops{instance="gw"} 0
```