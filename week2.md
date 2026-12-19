# Week 2 – OverTheWire Bandit (Level 11 → 20)

---

## Bandit Level 11

**Kết nối vào máy chủ**

```console
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit11@bandit.labs.overthewire.org
```

**Liệt kê danh sách các file và directory**

```console
bandit11@bandit:~$ ls -la
total 24
drwxr-xr-x   2 root     root     4096 Oct 25 13:37 .
drwxr-xr-x 150 root     root     4096 Oct 25 13:40 ..
-rw-r--r--   1 root     root      220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root     root     3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root     root      807 Feb 13  2026 .profile
-rw-r-----   1 bandit12 bandit11   49 Oct 25 13:37 data.txt
```

**Đọc nội dung file `data.txt`**

```console
bandit11@bandit:~$ cat data.txt
Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA
```

**Phân tích**

- Các từ bị đảo giữa chữ thường và chữ hoa theo gợi ý của đề.
- Gợi ý còn cho biết password được xoay (ROT13) ở 13 vị trí A-Z, a-z.
- Dùng lệnh `tr` để đọc từ stdin, cú pháp: `tr [tùy chọn] SET1 [SET2]`. Ký tự ở SET1 sẽ được ánh xạ 1-1 sang SET2.

```console
bandit11@bandit:~$ echo 'Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
```

---

## Bandit Level 12

**Đọc nội dung file `data.txt`** (dữ liệu dạng hexdump)

```console
bandit12@bandit:~$ cat data.txt
00000000: 1f8b 0808 ff05 de6a 0203 6461 7461 322e  .......j..data2.
00000010: 6269 6e00 0149 02b6 fd42 5a68 3931 4159  bin..I...BZh91AY
00000020: 2653 59b8 b8d3 6700 001d 7fff ffde cfce  &SY...g.........
00000030: 98f7 e7f5 b37f fe14 ffff effa d3ef ffa3  ................
00000040: fede b3f7 f3db fddf 7f77 fdfb b001 3b56  .........w....;V
00000050: 0400 6864 0f53 4681 a032 0d19 0006 8032  ..hd.SF..2.....2
00000060: 068d 0034 0000 d034 0018 8188 0000 0c02  ...4...4........
00000070: 6864 68c2 1a68 c353 4d10 68d0 d034 341a  hdh..h.SM.h..44.
00000080: 0323 4340 64d0 681a 1a64 3200 001a 340d  .#C@d.h..d2...4.
00000090: 001a 640d 0068 68d0 68d3 468d 3d41 a69b  ..d..hh.h.F.=A..
000000a0: 50c4 d006 80d3 4c4d 0329 ea03 4683 4064  P.....LM.)..F.@d
000000b0: 3468 3464 0310 321a 0019 3434 da80 c869  4h4d..2...44...i
000000c0: a680 1a06 4001 a69a 01a0 1a34 c9a0 0c80  ....@......4....
000000d0: 1a06 8191 a342 4c10 0104 0803 52d4 6c83  .....BL.....R.l.
000000e0: 5f43 e88b fe40 120a 1135 e1bd 6107 0a5a  _C...@...5..a..Z
000000f0: 00e7 ed2e 7251 5c72 13fe 7c46 4ca7 dc10  ....rQ\r..|FL...
00000100: 1dc6 b216 5e2b f5da b349 d088 6b63 4638  ....^+...I..kcF8
00000110: 0d51 1d6a 2bc2 54c1 edc2 4a16 d347 b6d9  .Q.j+.T...J..G..
00000120: 1b95 2f52 0dda 2386 53dc 2e36 2660 006a  ../R..#.S..6&`.j
00000130: 871c 125f 9b65 e978 bd67 7c24 9881 117f  ..._.e.x.g|$....
00000140: 9ecd 5fa1 18b6 e3d1 4130 9174 b9a8 8b10  .._.....A0.t....
00000150: 0d99 b69b 06bb b243 26bf 13d4 aade c86c  .......C&......l
00000160: 1917 8b09 23a6 889d 2926 822d c2c0 6d3c  ....#...)&.-..m<
00000170: 9eab eb42 a173 2ea0 ca50 a3b0 6396 bc0b  ...B.s...P..c...
00000180: 1005 5440 b1fb a767 3cf6 4470 2750 2d18  ..T@...g<.Dp'P-.
00000190: 1811 b5fd c7db 8cce 05dc da2b b6e6 3fa4  ...........+..?.
000001a0: 7154 e785 cdcf 472a 4627 d393 3489 c586  qT....G*F'..4...
000001b0: 3def 9496 d249 7cb9 8fc0 dd13 bf28 506e  =....I|......(Pn
000001c0: a903 f3c9 64f8 a322 e373 141e c939 d886  ....d..".s...9..
000001d0: f4dd 025e f57e ca25 49a5 bb91 4eb0 7b31  ...^.~.%I...N.{1
000001e0: 45de 1567 2d57 59ca 92ef 497a b13b eb81  E..g-WY...Iz.;..
000001f0: 5457 f789 3433 20e9 865b c788 090a 0100  TW..43 ..[......
00000200: 4d83 9145 a688 4469 847f d28d 80ad 3021  M..E..Di......0!
00000210: 2064 0bd8 1438 4b87 5ed8 01cc 5860 94b8   d...8K.^...X`..
00000220: 64bd e58f f659 2673 2403 9a32 ea7d ff95  d....Y&s$..2.}..
00000230: f4b3 4b3c 40ac ceef 3082 404f 161c 8b36  ..K<@...0.@O...6
00000240: 8038 2d13 8651 ec04 455d cd2c 686c 24bb  .8-..Q..E].,hl$.
00000250: 0e3d 36f0 a5d3 ff8b b922 9c28 485c 5c69  .=6......".(H\\i
00000260: b380 ecd2 26c9 4902 0000                 ....&.I...
```

**Tạo thư mục tạm thời và sao chép `data.txt` vào đó**

```console
bandit12@bandit:~$ mktemp -d
/tmp/tmp.bmB3kR9nEZ
bandit12@bandit:~$ cp data.txt /tmp/tmp.bmB3kR9nEZ
```

**Đổi tên thư mục và truy cập vào file `data.txt` vừa sao chép**

```console
bandit12@bandit:/tmp$ mv tmp.bmB3kR9nEZ thumuctamthoi
bandit12@bandit:/tmp$ cd thumuctamthoi
bandit12@bandit:/tmp/thumuctamthoi$ cat data.txt
(nội dung hexdump giống như ở trên)
```

**Phân tích**

- Muốn giải nén `data.txt` bằng `tar` thì phải đảo ngược file text thành dữ liệu nhị phân.
- Dùng `xxd -r` để chuyển từ hexdump về dữ liệu nhị phân.

**Các bước giải nén** (lặp đi lặp lại: dùng `file` kiểm tra loại → đổi đuôi → giải nén)

```console
bandit12@bandit:/tmp/thumuctamthoi$ xxd -r data.txt > data.bin
bandit12@bandit:/tmp/thumuctamthoi$ file data.bin
data.bin: gzip compressed data, was "data2.bin", last modified: Sun Oct 25 13:37:03 2026, max compression, from Unix, original size modulo 2^32 585
bandit12@bandit:/tmp/thumuctamthoi$ mv data.bin data.gz
bandit12@bandit:/tmp/thumuctamthoi$ gzip -d data.gz
bandit12@bandit:/tmp/thumuctamthoi$ file data
data: bzip2 compressed data, block size = 900k
bandit12@bandit:/tmp/thumuctamthoi$ mv data data.bz2
bandit12@bandit:/tmp/thumuctamthoi$ bzip2 -d data.bz2
bandit12@bandit:/tmp/thumuctamthoi$ file data
data: gzip compressed data, was "data4.bin", last modified: Sun Oct 25 13:37:03 2026, max compression, from Unix, original size modulo 2^32 20480
bandit12@bandit:/tmp/thumuctamthoi$ mv data data.gz
bandit12@bandit:/tmp/thumuctamthoi$ gzip -d data.gz
bandit12@bandit:/tmp/thumuctamthoi$ file data
data: POSIX tar archive (GNU)
bandit12@bandit:/tmp/thumuctamthoi$ tar -xvf data
data5.bin
bandit12@bandit:/tmp/thumuctamthoi$ ls -la
total 36
drwx------  2 bandit12 bandit12   100 Dec 18 02:54 .
drwxrwx-wt 75 root     root      2640 Dec 18 02:54 ..
-rw-rw-r--  1 bandit12 bandit12 20480 Dec 18 02:49 data
-rw-r-----  1 bandit12 bandit12  2646 Dec 18 02:38 data.txt
-rw-r--r--  1 bandit12 bandit12 10240 Oct 25 13:37 data5.bin
bandit12@bandit:/tmp/thumuctamthoi$ file data5.bin
data5.bin: POSIX tar archive (GNU)
bandit12@bandit:/tmp/thumuctamthoi$ tar -xvf data5.bin
data6.bin
bandit12@bandit:/tmp/thumuctamthoi$ tar -xvf data6.bin
data8.bin
bandit12@bandit:/tmp/thumuctamthoi$ tar -xvf data8.bin
bandit12@bandit:/tmp/thumuctamthoi$ file data8.bin
data8.bin: gzip compressed data, was "data9.bin", last modified: Sun Oct 25 13:37:03 2026, max compression, from Unix, original size modulo 2^32 49
bandit12@bandit:/tmp/thumuctamthoi$ mv data8.bin data8.gz
bandit12@bandit:/tmp/thumuctamthoi$ gzip -d data8.gz
bandit12@bandit:/tmp/thumuctamthoi$ file data8
data8: ASCII text
bandit12@bandit:/tmp/thumuctamthoi$ cat data8
The password is qQYQiHOBPR8zR61qxYqX45quvihF2uzk
```

**Tổng kết**

- Tệp `.gz` giải nén bằng `gzip -d`, tệp `.bz2` giải nén bằng `bzip2 -d`.
- Sau khi giải nén hết `.gz` và `.bz2` thì tiếp tục giải nén lớp `tar`.
- Luôn kiểm tra loại file bằng `file`, cuối cùng đọc nội dung bằng `cat`.

---

## Bandit Level 13

Ở level này được cho 1 file private key và cần tìm hiểu cách đăng nhập vào server bằng private key.

**Cơ chế hoạt động của private key** giống ổ khóa và chìa khóa:

- **Public key** là ổ khóa, có thể công khai ở bất kỳ đâu.
- **Private key** là chìa khóa, chỉ người tạo mới được sử dụng và không thể làm giả từ public key.
- Khi đăng nhập, user dùng private key để gửi "chữ ký đại diện" đến khớp với public key, chứ **không** gửi chính private key.
- Khi khớp đúng thì user đăng nhập được vào server.

**Tải private key về, cấp quyền và đăng nhập**

```console
┌──(kali㉿kali)-[~]
└─$ scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .
[... banner OverTheWire ...]
bandit13@bandit.labs.overthewire.org's password:
sshkey.private                                                  100% 2602     4.6KB/s   00:00

┌──(kali㉿kali)-[~]
└─$ chmod 600 sshkey.private

┌──(kali㉿kali)-[~]
└─$ ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
[... banner OverTheWire ...]
bandit14@bandit:~$
```

**So sánh password và private key**

| | Password | Private key |
|---|---|---|
| Cách hoạt động | User nhập password, password được mã hóa và truyền qua mạng, server so sánh với hash mật khẩu lưu ở server | User dùng file private key, "chữ ký đại diện" được truyền qua mạng, server khớp chữ ký với public key đã lưu |
| Khi bị tấn công | Rất dễ bị lộ mật khẩu | Chỉ lấy được "chữ ký đại diện", không phải private key để mở khóa |

---

## Bandit Level 14

- Yêu cầu: kết nối đến 1 cổng của máy từ xa. Đề gợi ý kết nối đến port `30000` trên `localhost`.
- Dùng `nc` hoặc `telnet` để kết nối, nhưng cần có password của level 14.
- Gợi ý ở level 13 nhắc đến việc password level 14 được đọc bằng đường dẫn tuyệt đối.

```console
bandit14@bandit:~$ cat /etc/bandit_pass/bandit14
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
```

**Cách 1: `nc`**

```console
bandit14@bandit:~$ nc localhost 30000
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
Correct!
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
```

**Cách 2: `telnet`**

```console
bandit14@bandit:~$ telnet localhost 30000
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
Correct!
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7

Connection closed by foreign host.
```

---

## Bandit Level 15

- Kết nối đến port `30001` trên `localhost` bằng SSL/TLS, dùng công cụ `openssl s_client`.
- `s_client` là công cụ trong `openssl`, đóng vai trò kết nối với cổng có mã hóa và đọc nội dung được mã hóa.
- Dùng password của level 14 để lấy password level 15.

```console
bandit15@bandit:~$ openssl s_client -connect localhost:30001
Connecting to 127.0.0.1
CONNECTED(00000003)
Can't use SSL_get_servername
depth=0 CN=SnakeOil
verify error:num=18:self-signed certificate
verify return:1
depth=0 CN=SnakeOil
verify return:1
---
Certificate chain
 0 s:CN=SnakeOil
   i:CN=SnakeOil
   a:PKEY: RSA, 4096 (bit); sigalg: sha256WithRSAEncryption
   v:NotBefore: Jun 10 03:59:50 2024 GMT; NotAfter: Jun  8 03:59:50 2034 GMT
---
Server certificate
-----BEGIN CERTIFICATE-----
MIIFBzCCAu+gAwIBAgIUBLz7DBxA0IfojaL/WaJzE6Sbz7cwDQYJKoZIhvcNAQEL
BQAwEzERMA8GA1UEAwwIU25ha2VPaWwwHhcNMjQwNjEwMDM1OTUwWhcNMzQwNjA4
MDM1OTUwWjATMREwDwYDVQQDDAhTbmFrZU9pbDCCAiIwDQYJKoZIhvcNAQEBBQAD
ggIPADCCAgoCggIBANI+P5QXm9Bj21FIPsQqbqZRb5XmSZZJYaam7EIJ16Fxedf+
jXAv4d/FVqiEM4BuSNsNMeBMx2Gq0lAfN33h+RMTjRoMb8yBsZsC063MLfXCk4p+
09gtGP7BS6Iy5XdmfY/fPHvA3JDEScdlDDmd6Lsbdwhv93Q8M6POVO9sv4HuS4t/
jEjr+NhE+Bjr/wDbyg7GL71BP1WPZpQnRE4OzoSrt5+bZVLvODWUFwinB0fLaGRk
GmI0r5EUOUd7HpYyoIQbiNlePGfPpHRKnmdXTTEZEoxeWWAaM1VhPGqfrB/Pnca+
vAJX7iBOb3kHinmfVOScsG/YAUR94wSELeY+UlEWJaELVUntrJ5HeRDiTChiVQ++
wnnjNbepaW6shopybUF3XXfhIb4NvwLWpvoKFXVtcVjlOujF0snVvpE+MRT0wacy
tHtjZs7Ao7GYxDz6H8AdBLKJW67uQon37a4MI260ADFMS+2vEAbNSFP+f6ii5mrB
18cY64ZaF6oU8bjGK7BArDx56bRc3WFyuBIGWAFHEuB948BcshXY7baf5jjzPmgz
mq1zdRthQB31MOM2ii6vuTkheAvKfFf+llH4M9SnES4NSF2hj9NnHga9V08wfhYc
x0W6qu+S8HUdVF+V23yTvUNgz4Q+UoGs4sHSDEsIBFqNvInnpUmtNgcR2L5PAgMB
AAGjUzBRMB0GA1UdDgQWBBTPo8kfze4P9EgxNuyk7+xDGFtAYzAfBgNVHSMEGDAW
gBTPo8kfze4P9EgxNuyk7+xDGFtAYzAPBgNVHRMBAf8EBTADAQH/MA0GCSqGSIb3
DQEBCwUAA4ICAQAKHomtmcGqyiLnhziLe97Mq2+Sul5QgYVwfx/KYOXxv2T8ZmcR
Ae9XFhZT4jsAOUDK1OXx9aZgDGJHJLNEVTe9zWv1ONFfNxEBxQgP7hhmDBWdtj6d
taqEW/Jp06X+08BtnYK9NZsvDg2YRcvOHConeMjwvEL7tQK0m+GVyQfLYg6jnrhx
egH+abucTKxabFcWSE+Vk0uJYMqcbXvB4WNKz9vj4V5Hn7/DN4xIjFko+nREw6Oa
/AUFjNnO/FPjap+d68H1LdzMH3PSs+yjGid+6Zx9FCnt9qZydW13Miqg3nDnODXw
+Z682mQFjVlGPCA5ZOQbyMKY4tNazG2n8qy2famQT3+jF8Lb6a4NGbnpeWnLMkIu
jWLWIkA9MlbdNXuajiPNVyYIK9gdoBzbfaKwoOfSsLxEqlf8rio1GGcEV5Hlz5S2
txwI0xdW9MWeGWoiLbZSbRJH4TIBFFtoBG0LoEJi0C+UPwS8CDngJB4TyrZqEld3
rH87W+Et1t/Nepoc/Eoaux9PFp5VPXP+qwQGmhir/hv7OsgBhrkYuhkjxZ8+1uk7
tUWC/XM0mpLoxsq6vVl3AJaJe1ivdA9xLytsuG4iv02Juc593HXYR8yOpow0Eq2T
U5EyeuFg5RXYwAPi7ykw1PW7zAPL4MlonEVz+QXOSx6eyhimp1VZC11SCg==
-----END CERTIFICATE-----
subject=CN=SnakeOil
issuer=CN=SnakeOil
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Protocol: TLSv1.3
Server public key is 4096 bit
Verify return code: 18 (self-signed certificate)
---
[... Post-Handshake New Session Ticket được lược bớt ...]
read R BLOCK
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
Correct!
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V

closed
```

---

## Bandit Level 16

**Dò port**

- Đề gợi ý trong dải port `31000 - 32000` có máy chủ đang lắng nghe và hỗ trợ SSL/TLS.
- Dùng `nmap -sV` để dò và kiểm tra phiên bản dịch vụ của từng port.

```console
bandit16@bandit:~$ nmap -sV -p 31000-32000 localhost
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-19 09:10 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00013s latency).
Other addresses for localhost (not scanned): ::1
Not shown: 996 closed tcp ports (conn-refused)
PORT      STATE SERVICE     VERSION
31046/tcp open  echo
31518/tcp open  ssl/echo
31691/tcp open  echo
31790/tcp open  ssl/unknown
31960/tcp open  echo
[... fingerprint của port 31790 được lược bớt ...]

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 122.89 seconds
```

**Phân tích**

- Có 2 cổng hỗ trợ SSL là `31518` và `31790`, khác nhau ở `echo` và `unknown`.
- `echo`: vọng lại những gì được gửi tới khi thăm dò.
- `unknown`: im lặng khi thăm dò → kiểm tra `ssl/unknown` (port `31790`).

```console
bandit16@bandit:~$ ncat --ssl localhost 31790
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
Correct!
-----BEGIN OPENSSH PRIVATE KEY-----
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
-----END OPENSSH PRIVATE KEY-----
```

**Dùng private key để vào level 17**

Cổng này trả về private key nên áp dụng tương tự level 13:

1. Tạo file trong thư mục tạm.
2. Copy nội dung private key vào file.
3. Tải file về máy.
4. Cấp quyền `600`.
5. Dùng private key để kết nối level 17.

```console
┌──(kali㉿kali)-[~]
└─$ scp -P 2220 bandit16@bandit.labs.overthewire.org:/tmp/tmp.privatekey/key.private .
[... banner OverTheWire ...]
bandit16@bandit.labs.overthewire.org's password:
key.private

┌──(kali㉿kali)-[~]
└─$ chmod 600 key.private

┌──(kali㉿kali)-[~]
└─$ ssh -i key.private -p 2220 bandit17@bandit.labs.overthewire.org
[... banner OverTheWire ...]
bandit17@bandit:~$
```

---

## Bandit Level 17

- Có 2 file `passwords.new` và `passwords.old`, cần tìm sự khác biệt giữa 2 file để xem dòng password nào bị chỉnh sửa.
- Dòng bị chỉnh sửa ở file **new** chính là password để sang level 18.

```console
bandit17@bandit:~$ diff passwords.new passwords.old
42c42
< OQxXZjELndr90zuhOTDYBEomI0SZITXI
---
> 1WJHmb0k7TH4piWp9Pd0lsruErLQZrR9
bandit17@bandit:~$ cat passwords.new | grep 'OQxXZjELndr90zuhOTDYBEomI0SZITXI'
OQxXZjELndr90zuhOTDYBEomI0SZITXI
```

---

## Bandit Level 18

Kết nối vào máy chủ như bình thường:

```console
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit18@bandit.labs.overthewire.org
[... banner OverTheWire ...]
bandit18@bandit.labs.overthewire.org's password:
[... banner OverTheWire ...]
Byebye !
Connection to bandit.labs.overthewire.org closed.
```

**Phân tích**

- Có ai đó đã sửa nội dung file (`.bashrc`) để khi đăng nhập vào là bị đóng kết nối luôn.
- Gợi ý của đề: password nằm trong file `readme` ở thư mục chính.
- → Không đăng nhập để đọc file như bình thường, mà **đăng nhập và chạy luôn lệnh đọc file trong cùng 1 câu lệnh**.

```console
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit18@bandit.labs.overthewire.org "cat /home/bandit18/readme"
[... banner OverTheWire ...]
bandit18@bandit.labs.overthewire.org's password:
KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI
```

---

## Bandit Level 19

Khi liệt kê file, có 1 file khác so với bình thường:

```console
bandit19@bandit:~$ ls -la
total 36
drwxr-xr-x   2 root     root      4096 Oct 25 13:37 .
drwxr-xr-x 150 root     root      4096 Oct 25 13:40 ..
-rw-r--r--   1 root     root       220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root     root      3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root     root       807 Feb 13  2026 .profile
-rwsr-x---   1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do
```

**Phân tích**

- File `bandit20-do` có bit **setuid** (`rws`): khi ai đó chạy file, chương trình sẽ chạy với quyền của **chủ file**.
- → Chạy `bandit20-do` thì chương trình có quyền của `bandit20`.
- Gợi ý: password nằm ở đường dẫn tuyệt đối `/etc/bandit_pass/`, nên đọc file với quyền của `bandit20`.

```console
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA
```

---

## Bandit Level 20

**Phân tích**

- Trong gợi ý có tệp setuid (`suconnect`), dùng để kết nối đến chính `localhost` của máy và cần đọc được dòng password của level 20 thì mới trả về password level 21.
- → Cần mở và chạy song song 2 terminal: một bên mở cổng gửi password, một bên kiểm tra password.
- → Dùng `tmux` để chia thành 2 cửa sổ terminal trong cùng 1 phiên.

Hai bên làm việc như sau:

- Bên trái: `ncat -l <port>` chờ kết nối và gửi password level 20.
- Bên phải: `./suconnect <port>` kết nối với bên đã mở cổng và kiểm tra password; nếu đúng thì trả về password của level kế tiếp.

**Terminal bên trái**

```console
bandit20@bandit:~$ ncat -l 1234
4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA
bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY
```

**Terminal bên phải**

```console
bandit20@bandit:~$ ./suconnect 1234
Read: 4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA
Password matches, sending next password
```
