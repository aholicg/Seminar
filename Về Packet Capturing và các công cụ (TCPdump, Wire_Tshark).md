---
title: 'Về Packet Capturing và các công cụ (TCPdump, Wire/Tshark)'

---

# Về Packet Capturing và các công cụ (TCPdump, Wire/Tshark)

Bạn đã bao giờ tự hỏi làm thế nào dữ liệu di chuyển trên Internet? Khi gửi một email, tải một trang web, hay stream một video, tất cả đều được chia nhỏ thành các gói tin (packets) và truyền đi qua một mạng lưới phức tạp. Nhưng làm sao để "bắt" và phân tích những gói tin này? Đó chính là lúc Packet Capturing (bắt gói tin) phát huy sức mạnh.

Packet Capturing là một kĩ thuật quan trọng trong Cybersecurity. Trước khi đi sâu vào kĩ thuật này, hãy cùng xây dựng nền tảng về mạng máy tính – từ cách dữ liệu được đóng gói, định tuyến (routing), đến vai trò của các tầng (layer) trong mô hình OSI và TCP/IP.

#
Bài viết này bao gồm các phần:
1. Kiến thức nền về mạng máy tính
2. Về công cụ tcpdump
3. Công cụ Wireshark và Tshark
4. Tham khảo, bài học từ các nghiên cứu/real-world cases

## 1. Kiến thức nền về mạng máy tính
Trong mạng máy tính, quá trình truyền dữ liệu được tổ chức theo mô hình phân tầng (layers), trong đó mỗi layer có một chức năng riêng.
Có 2 mô hình Networking classic là OSI và TCP/IP, trong đó, mô hình TCP/IP được sử dụng phổ biến hơn. Có nhiều lý do cho sự ưu tiên này, trong đó có thể kể đến như: 
* Bad timing: Mô hình OSI chỉ hoàn thiện sau khi đã có một lượng lớn thời gian và tiền bạc đổ vào nghiên cứu mô hình TCP/IP.
* Vấn đề chính trị: TCP/IP gắn chặt với Unix, giúp nó phổ biến trong giới học thuật, còn OSI không có lợi thế này.
![bilde](https://hackmd.io/_uploads/ryczbIOaJl.png)

Theo mô hình OSI, có thể kể đến một số layers mà chúng ta thường xuyên làm việc với nhất là:
* Layer 2 (Data-link): Quản lý giao tiếp trong mạng cục bộ (Ethernet, Wi-Fi).
* Layer 3 (Network): xác định địa chỉ IP, giúp dữ liệu đến đúng đích.
* Layer 4 (Transport): truyền dữ liệu qua TCP/UDP 
* Layer 7 (Application): Cung cấp giao tiếp giữa người dùng và ứng dụng, là nơi làm việc của các protocol như HTTP, DNS, SMTP...

Việc hiểu về ý nghĩa của các protocols cũng là rất quan trọng trong packet capturing, nên tiếp theo, hãy cùng tìm hiểu thêm về các protocol thường gặp.


| Layer          |Protocol              |Chức năng     |
| --------       | --------             | -------- |
|Network Layer   |IP (Internet Protocol)|định tuyến (routing), đóng gói, phân mảnh và tái hợp gói tin để truyền dữ liệu giữa các máy tính qua mạng.    |
|Transport Layer |TCP (Transmission Control Protocol)|Đảm bảo truyền dữ liệu chính xác|
|          |UDP (User Datagram Protocol)|Gửi dữ liệu nhanh mà không kiểm soát lỗi|
|Application Layer|HTTP (Hypertext Transfer Protocol)|Truyền tải dữ liệu web|

Đọc thêm về các protocol cụ thể ở từng layer [ở đây](https://en.wikipedia.org/wiki/List_of_network_protocols_(OSI_model)#) 

Hầu hết ứng dụng hoạt động ở Application layer (HTTP, HTTPS,..) nhưng vẫn dựa vào TCP/TLS ở Transport layer để đảm bảo độ tin cậy.
Các ứng dụng cần hiệu suất cao (game, streaming) thườn hoạt động trực tiếp ở Transport layer (UDP) để giảm độ trễ.
Mỗi layer phụ thuộc vào layer dưới nó để hoạt động, đảm bảo dữ liệu được truyền tải đúng cách.

Mỗi layer có một nhiệm vụ riêng và dữ liệu đi qua mỗi layer sẽ được "đóng gói" theo một đơn vị gọi là PDU (Protocol Data Unit). Ví dụ:
-  Ở tầng Liên kết dữ liệu (Data Link), PDU là Frame.
-  Ở tầng Mạng (Network), PDU là Packet.
-  Ở tầng Vận chuyển (Transport), PDU là Segment (TCP) hoặc Datagram (UDP).
![bilde](https://hackmd.io/_uploads/rJYjoUdaJx.png)

Như vậy, trong Packet capturing, “Packet” mà chúng ta nói đến thực chất là một loại PDU.
Để dễ so sánh, hình dưới đây minh hoạ các thành phần của 1 packet được capture bởi Wireshark tương ứng với từng phần nào trong các layer của 1 PDU.
![bilde](https://hackmd.io/_uploads/r1UZ3IOpkl.png)
Khi phân tích một PDU, ta cần lưu ý khái niệm đóng gói (encapsulation). Khi dữ liệu di chuyển qua các layer, mỗi layer sẽ bao bọc dữ liệu của các tầng trước đó trong một "lớp vỏ" mới, gọi là quá trình đóng gói. Lớp vỏ này thêm các thông tin cần thiết của layer đó vào phần header của PDU.
Giải thích các thành phần của 1 PDU theo như ảnh trên:
* Frame (Layer 2 - Data-link): truyền dữ liệu thô (bits) qua mạng vật lý (vd: Ethernet).
* Packet (Layer 3 - Network): chứa địa chỉ IP nguồn và địa chỉ IP đích.
* Segment/Datagram (Layer 4 - Transportation):
1. TCP là protocol hướng kết nối, đảm bảo truyền dữ liệu chính xác, nên TCP-Segment chứa nhiều thông tin quan trọng:
Source Port → Xác định ứng dụng gửi dữ liệu.
Destination Port → Xác định ứng dụng nhận dữ liệu.
Sequence Number → Đánh số thứ tự từng phần dữ liệu để sắp xếp lại.
Acknowledgment Number → Dùng để xác nhận đã nhận được dữ liệu từ phía gửi
Header Length → Kích thước phần tiêu đề TCP.
Flags → Gồm SYN (synchronize), ACK (acknowledge), FIN, RST... để quản lý kết nối.
Window Size → Xác định lượng dữ liệu có thể nhận mà không bị quá tải.
Checksum → Kiểm tra lỗi trong quá trình truyền dữ liệu.
Data/Payload) → Nội dung gửi đi.
2. UDP là giao thức không hướng kết nối, truyền dữ liệu nhanh nhưng không đảm bảo độ tin cậy, nên UDP Datagram đơn giản hơn:
Source Port
Destination Port
Length → Tổng kích thước của UDP Datagram.
Checksum
Data/Payload

* Data (Layer 5-6-7): Dữ liệu thô trước khi được đóng gói.

Vậy, để dễ hình dung về packet capturing, hãy tưởng tượng dữ liệu trên mạng giống như một bưu kiện gửi qua nhiều trạm kiểm soát:
* Khi gửi một món hàng (dữ liệu), nó sẽ được đóng gói vào hộp (PDU).
* Trước khi rời kho, hộp được dán nhãn vận chuyển (địa chỉ MAC, IP, cổng…).
* Trên đường đi, mỗi trạm kiểm soát (mỗi layer) sẽ kiểm tra nhãn dán tương ứng với trách nhiệm của họ.
![bilde](https://hackmd.io/_uploads/S1msGwOT1g.png)

## 2. Công cụ TCPDump 
### a. Cơ chế hoạt động
TCPDump hoạt động từ tầng mạng tương ứng với layer 2 của OSI model, trực tiếp truy cập vào NIC - Network interface controller. Công cụ này sử dụng thư viện pcap/libpcap để lấy dữ liệu từ NIC, và có thể chuyển NIC sang chế độ "promiscuous" - chế độ cho phép thu nhận tất cả packet trên mạng LAN, thay vì chỉ những packet gửi đến thiết bị của mình.
> Về NIC: là thiết bị vật lý trực tiếp thu nhận tín hiệu (packet) từ dây mạng ethernet hoặc sóng Wi-Fi. 

Khả năng đó của TCPDump cũng là lý do ta cần quyền root khi làm việc với công cụ này.

Như vậy, công cụ TCPdump, hay các packet sniffer khác như Wireshark/tshark, hoạt động giống như một nhân viên hải quan tại kho hàng, ghi lại thông tin trên kiện hàng, từ nhãn dán bên ngoài (Ethernet, IP, TCP/UDP) đến nội dung bên trong (payload),...

### Usage
TCPDump chủ yếu dùng để capture chứ không được thiết kế để đi sâu vào phân tích các file PCAP (file chứa các packet đã được capture).

Một số usecase chính của công cụ này:
* Liệt kê các interface đang hiện diện có thể dùng để capture packet
![bilde](https://hackmd.io/_uploads/rypzFDuTJx.png)
> Về interface: Là phiên bản phần mềm của NIC do hệ điều hành tạo ra. Mỗi NIC vật lý có thể có nhiều interface

* Chọn interface cụ thể để capture:
![bilde](https://hackmd.io/_uploads/rkn2tw_pJl.png)

* Thêm hex và ASCII output trong packet được capture:
![bilde](https://hackmd.io/_uploads/S13Wsvuakg.png)

* Tạo file mới mỗi x timestamp với argument -G
```bash
$ sudo tcpdump -w cap-%Y%m%d%H%M%S.pcap -G 1
Password: 
tcpdump: listening on wlp0s20f3, link-type EN10MB (Ethernet), snapshot length 262144 bytes
^C661 packets captured
727 packets received by filter
0 packets dropped by kernel
$ ls
cap-20250401022344.pcap cap-20250401022340.pcap cap-20250401022341.pcap
```

* Lọc hướng của packet capture trực tiếp tại NIC:

```bash
$ sudo tcpdump -Q in → Chỉ capture packet gửi đến.
$ sudo tcpdump -Q out → Chỉ capture packet gửi đi.
```
* Chia nhỏ file capture thành từng phần 100MB, chỉ lưu tối đa 10 file gần nhất.
```bash
$ sudo tcpdump -w capture.pcap -C 100 -W 10 
```

## 3. Công cụ Wireshark và Tshark:
So với TCPDump, Wireshark và Tshark cũng có khả năng capture và có chung cơ chế hoạt động với TCPDump. Tuy nhiên, 2 công cụ này được thiết kế chuyên sâu cho packet analyzing - phân tích các gói tin từ file PCAP sẵn có. 
Wireshark và Tshark đều là các công cụ open source, có thể coi là 2 packet analyzers nổi tiếng nhất hiện nay. 

### Usage

#### a. Wireshark

**Home navigation**
![bilde](https://hackmd.io/_uploads/Sye0S9daJl.png)
Để bắt đầu capture, chọn: ![bilde](https://hackmd.io/_uploads/SyuoIcdTke.png) và chọn ![bilde](https://hackmd.io/_uploads/Bkya8qupJg.png) để dừng capture. 
Lưu ý: Promiscuous mode mặc định tắt trong Wireshark. Để bật, cần vào Capture -> Options -> ![bilde](https://hackmd.io/_uploads/rkwfv9_pJe.png)

---
**Main interface**
![bilde](https://hackmd.io/_uploads/ryYID5uTyg.png)

Main interface gồm 3 panels:

* Packet List Pane: Danh sách các packets, bao gồm các field timestamp, src, dst, protocol, length (byte), info (thay đổi tùy theo loại protocol mà packet đó sử dụng. Nó sẽ hiển thị, ví dụ, loại truy vấn đối với một packet DNS):
![bilde](https://hackmd.io/_uploads/SkyyK5OaJl.png)

* Packet Details Pane: Chi tiết của từng packet theo networking layer 
![bilde](https://hackmd.io/_uploads/S10Ku5uTkl.png)
->
![bilde](https://hackmd.io/_uploads/BJZLdc_T1g.png)

* Packet Bytes Pane: Dữ liệu thô của packet dưới dạng hex và ASCII. Khi họn một trường từ packet detail pane, nó sẽ được highlight màu xanh trong Packet Bytes pane.
![bilde](https://hackmd.io/_uploads/By8-tqu6Jl.png)
---
**Thanh Toolbar**
Các option và việc sử dụng filter, tính năng search - những workflow quan trọng nhất trong packet analyze sẽ được thực hiện ở phần Toolbar này. 
![bilde](https://hackmd.io/_uploads/r1mpjq_p1e.png)
Trong các tab ở Toolbar, có 3 tabs mà ta sẽ thường dùng đến nhất là File, Edit, và Statistics.
* Tab File:
Tab file thường được dùng để export object - trích xuất các file. Chức năng này là đặc biệt quan trọng trong trích xuất các file malware được truyền tải, chứa trong các packet được captured.
![bilde](https://hackmd.io/_uploads/SJoAh5uaye.png)

* Tab Edit:
Có 1 option thú vị là Preference -> Protocol -> HTTP -> các options Reassemble. Việc phân nhỏ file được truyền về máy qua protocol HTTP thành từng "chunk" trong các packet riêng biệt là hoàn toàn khả thi, và nếu xảy ra thì sẽ gây khó khăn rất lớn cho việc xác định các phần của 1 malware chứa trong những packet nào. 
Việc chọn các option Reassemble này giúp loại bỏ khả năng đó. 
![bilde](https://hackmd.io/_uploads/HkvXAqua1l.png)
![bilde](https://hackmd.io/_uploads/HJRFRcu61g.png)

* Tab Statistics
Tab Statistics thì có 2 phần quan trọng là Protocol Hierarchy và Conversations.

1. Protocol Hierarchy
Hiển thị các protocol có trong các packet. Giúp có cái nhìn tổng quan về nội dung của file capture. Ví dụ, từ hình bên dưới có thể thấy có mặt protocol HTTP, và một số packet HTTP còn có chứa các đối tượng đáng quan tâm như là media và JPEG file.
![bilde](https://hackmd.io/_uploads/HkZqkod6yg.png)
![bilde](https://hackmd.io/_uploads/B13_kj_61g.png)

2. Conversations
Hiển thị những giao tiếp mạng giữa 2 endpoints cụ thể.
ví dụ: IP conversation thì bao gồm tất cả những packet dùng IP giữa 2 thiết bị cụ thể.
![bilde](https://hackmd.io/_uploads/ry9jkjupyl.png)
![bilde](https://hackmd.io/_uploads/By-kgo_Tke.png)

---
**Syntax của một số filters thường dùng**
Số lượng filters của Wireshark gần như là vô hạn, vì vậy ở đây chỉ liệt kê 1 số filter thường dùng nhất. Khi làm việc với Wireshark, việc tra cứu thêm filter phù hợp cho nhiệm vụ mình đang thực hiện là hoàn toàn cần thiết.
![bilde](https://hackmd.io/_uploads/HyHQfoOTJl.png)
Tham khảo thêm các filter [tại đây](https://www.wireshark.org/docs/man-pages/wireshark-filter.html)

---
**Một số workflows quan trọng**
1. Time sorting and reference
Trong ảnh dưới đây, nhìn thoáng qua thì có vẻ là 1 file pcap bình thường, nhưng nếu để ý kĩ cột Time -> các packet này không được sắp xếp theo đúng thứ tự thời gian và có 1 vài packet có trường time âm vì packet có số thứ tự 1 được set làm time reference.
![bilde](https://hackmd.io/_uploads/By7nGs_pJl.png)
![bilde](https://hackmd.io/_uploads/ry6JQjdayg.png)
Để sắp xếp lại các packet theo đúng trình tự thời gian thì làm chỉ cần nháy chuột vào tiêu đề cột Time, nháy thêm lần nữa để sắp xếp theo trình tự ngược lại.
![bilde](https://hackmd.io/_uploads/BJ1mmsu61e.png)
![bilde](https://hackmd.io/_uploads/ByR7Qiu61l.png)
Và để set 1 packet khác làm time reference thì nháy chuột phải vào packet đó rồi chọn option như hình dưới, hoặc chỉ cần nháy chuột vào packet đó rồi chọn tổ hợp phím Ctrl+T
![bilde](https://hackmd.io/_uploads/HksjXo_6Je.png)

2. Follow  stream
Đây có thể coi là workflow quan trọng nhất khi làm việc với Wireshark.
Khi chọn 1 packet -> follow -> <protocol> stream, ví dụ HTTP stream
![bilde](https://hackmd.io/_uploads/SJsmEou61l.png)
thì kết quả sẽ được 1 cửa sổ hiển thị toàn bộ dữ liệu (payload) của tất cả các packet thuộc cùng một luồng (stream) giữa hai địa chỉ nguồn và đích của packet đã chọn.
![bilde](https://hackmd.io/_uploads/SJYBEid6yg.png)

---
**Advanced usage: HTTPS packet capturing**
HTTPS là phiên bản an toàn của HTTP. Dữ liệu truyền bằng HTTPS được mã hóa bằng TLS (Transport Layer Security) và SSL (Secure Sockets Layer) - giúp truyền dữ liệu giữa trình duyệt và máy chủ web một cách mã hóa và bảo mật. 
Lưu ý: Một trang web sử dụng HTTPS không có nghĩa là trang web đó hoàn toàn không độc hại, mà chỉ là bên thứ 3 sẽ khó xâm nhập vào thông tin trao đổi giữa bạn và trang web đó hơn.

Để phân giải các packet HTTPS thì ta cần 1 "chìa khóa" tên là SSLKEYLOGFILE. Nếu file PCAP mà ta đang phân tích chứa những packet không phải capture từ trên máy của mình thì ta phải tìm cách khác để có được SSLKEYLOGFILE.
Ở đây sẽ giới thiệu workflow để lấy SSLKEYLOGFILE khi capture packet từ máy của mình. 
Bước 1: tắt hết các browser session (Chrome, Firefox...)
Bước 2: mở terminal
Bước 3: Set SSLKEYLOGFILE environment variable với syntax:
```bash
$ export SSLKEYLOGFILE="/home/<account_name>/sslkeylogfile.log"
```
Bước 4: mở Wireshark và tiến hành capture        
Bước 5: [1] mở 1 browser trong cùng terminal đó. SSLKEYLOGFILE sẽ được log vào file sslkeylogfile.log đã tạo ở trên.
Bước 6: lọc các packet HTTPS bằng filter "tls" 
Bước 7: tương tự như workflow với tab Edit đã đề cập ở phía trên, nhưng ở đây chọn protocol TLS thay vì HTTP:
![bilde](https://hackmd.io/_uploads/S1-4Kiupkg.png) 
Bước 8: quay lại các packet đã lọc để phân 
tích.

[1] Lý do tại sao cần tắt hết browser trước và mở lại trong cùng terminal liên quan đến cách environment variable hoạt động:
* Environment variable chỉ được thiết lập khi một tiến trình (session) khởi động. Nếu Firefox hoặc Chrome đã chạy từ trước, việc thiết lập SSLKEYLOGFILE sẽ không ảnh hưởng đến các phiên bản đang hoạt động đó.
* Environment variable SSLKEYLOGFILE chỉ được thiết lập trong session terminal nơi nó được định nghĩa. Khi bạn khởi chạy trình duyệt từ cùng một terminal, trình duyệt sẽ kế thừa varible này.

---    
#### b. Tshark
Không chỉ đơn thuần là phiên bản CLI của Wireshark, Tshark cũng offer một số đặc điểm ưu việt.
Về syntax cơ bản thì Tshark rất giống với TCPDump:
![bilde](https://hackmd.io/_uploads/rkEm5o_aJx.png)
nên về Tshark, ở đây sẽ đề cập đến những ưu điểm vượt trội của nó so với Wireshark.

1. Thay vì sử dụng tính năng "find a packet", hoàn toàn có thể sử dụng
```bash
$ tshark -r file.pcap --hexdump all |  grep "[expression]"
```
để tìm kiếm và copy từ terminal, dễ dàng hơn phiên bản GUI của Wireshark.
2. Khi làm việc với các file pcap lớn
```bash
$ tshark -r large_capture.pcap -Y "tcp" -w tcp_only.pcap 
```
-> lọc hiệu quả, tốn ít thời gian xử lý hơn Wireshark 
3. editcap cũng là 1 command line tool cùng project với Wire/Tshark:
```bash
$ editcap -c 50 capture.pcapng chunked.pcapng
$ ls
capture.pcapng                       chunked_00024_20250224155450.pcapng  chunked_00049_20250224160504.pcapng
chunked_00000_20250224154915.pcapng 
...
```
Command trên giúp phân mảnh (chunk) file PCAP ban đầu ra thành các mảnh, mỗi mảnh chứa tối đa 50 packets.

4. Tshark rất hiệu quả trong việc lọc ra các trường cụ thể trong 1 packet, đặc biệt là khi kết hợp với các CLI tools khác.
![bilde](https://hackmd.io/_uploads/HknrTsuake.png)
```bash
$ tshark -r Takedown.pcap -Y "dns" -T fields -e dns.qry.name | sort -u
badbutperfect.com
escuelademarina.com
```
Command trên lọc ra các domain riêng biệt từ 1 file PCAP chứa nhiều packet với DNS query có thể  trùng nhau.

## 4. Tham khảo, bài học từ các nghiên cứu, real-world cases
**MiTM using Wireshark**
Tấn công Man-in-the-Middle (MitM) xảy ra khi kẻ tấn công chặn hoặc thay đổi dữ liệu trong quá trình giao tiếp giữa hai bên mà không có sự cho phép của họ. Điều này có thể dẫn đến nghe lén, giả mạo dữ liệu, hoặc thậm chí chiếm quyền phiên làm việc. Việc phát hiện các cuộc tấn công này rất quan trọng để bảo vệ tính toàn vẹn và bảo mật của dữ liệu.

**Phát hiện tấn công MitM bằng Wireshark**
Một số phương pháp có thể xác định các cuộc tấn công MitM:
* Filter ARP packet: nếu thấy nhiều phản hồi chứa địa chỉ MAC khác nhau cho cùng một địa chỉ IP, đó có thể là ARP poisoning – một kỹ thuật phổ biến trong tấn công MitM.
![bilde](https://hackmd.io/_uploads/SJ0n1n_T1x.png)
* Kiểm tra nếu có packet TCP/UDP trùng lặp -> dấu hiệu packet injection/packet tampering
* Dùng tính năng "Follow TCP Stream" của Wireshark để kiểm tra từng stream.
    
---
> Written by 9r3y
---

