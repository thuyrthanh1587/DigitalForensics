#BANDIT LEVEL 11

*Kết nối vào máy chủ
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit11@bandit.labs.overthewire.org

*Liệt kê danh sách các file và directory
bandit11@bandit:~$ ls -la
total 24
drwxr-xr-x   2 root     root     4096 Oct 25 13:37 .
drwxr-xr-x 150 root     root     4096 Oct 25 13:40 ..
-rw-r--r--   1 root     root      220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root     root     3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root     root      807 Feb 13  2026 .profile
-rw-r-----   1 bandit12 bandit11   49 Oct 25 13:37 data.txt

*Đọc nội dung file data.txt
bandit11@bandit:~$ cat data.txt
Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA

*Thấy các từ được sắp xếp đảo giữa chữ thường với chữ hoa theo gợi ý của đề
Gợi ý còn cho biết password được xoay ở 13 vị trí A-Z, a-z
Dùng lệnh tr để đọc từ stdin theo cú pháp
tr [tùy chọn] SET1 [SET2], từ được chọn ở SET 1 sẽ ánh xạ 1-1 sang SET2
bandit11@bandit:~$ echo 'Gur cnffjbeq vf TEBbmJCB8DlA0zTewHxVQ0JPLxMvDkeA' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN

#BANDIT LEVEL 12

*Đọc nội dung file data.txt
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

*Tạo một file tạm thời ở thư mục và sao chép data.txt vào thư mục tạm thời
bandit12@bandit:~$ mktemp -d
/tmp/tmp.bmB3kR9nEZ
bandit12@bandit:~$ cp data.txt /tmp/tmp.bmB3kR9nEZ

*Đổi tên thư mục và truy cập vào file data.txt đã được sao chép vào
bandit12@bandit:/tmp$ mv tmp.bmB3kR9nEZ thumuctamthoi
bandit12@bandit:/tmp$ cd thumuctamthoi
bandit12@bandit:/tmp/thumuctamthoi$ cat data.txt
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

*Muốn giải nén được file data.txt bằng lệnh tar thì phải đảo ngược
file.txt thành ASCII text
*Sử dụng xxd -r để đảo ngược từ file chứ dữ liệu hexdump về dữ liệu nhị phân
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

*Trong quá trình giải nén, tệp còn ở dạng .gz, .bz2 cần được giải nén
Sử dụng công cụ gzip -d để giải nén tệp .gz, bzip2 -d để giải nén tệp .bz2
Sau khi giải nén hết các tệp .gz, .bz2 thì tiếp tục giải nén lớp tar
và kiểm tra loại file bằng công cụ file, cuối cùng là đọc nội dung bằng cat.

#BANDIT LEVEL 13

*Ở level này được cho 1 file private key và cần tìm hiểu cách đăng nhập vào server bằng private key
Cơ chế hoạt động của private key như ổ khóa và chìa khóa.
Public key là ổ khóa, có thể công khai ở bất kỳ đâu
Private key là chìa khóa, chỉ có người tạo mới được sử dụng và không thể làm giả từ public key
Khi dùng, user sử dụng private key để gửi 'chữ ký đại diện' của private key đến để khớp với public key chứ không gửi private key
Khi khớp đúng thì user sẽ đăng nhập được vào server.
┌──(kali㉿kali)-[~]
└─$ scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-0
bandit13@bandit.labs.overthewire.org's password: 
sshkey.private                                                                                                                                                                  100% 2602     4.6KB/s   00:00    
                                                                                                                                                                                                                  
┌──(kali㉿kali)-[~]
└─$ chmod 600 sshkey.private                                                                                                     
                                                                                                                                                                                                                  
┌──(kali㉿kali)-[~]
└─$ ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-0

      ,----..            ,----,          .---.
     /   /   \         ,/   .`|         /. ./|
    /   .     :      ,`   .'  :     .--'.  ' ;
   .   /   ;.  \   ;    ;     /    /__./ \ : |
  .   ;   /  ` ; .'___,/    ,' .--'.  '   \' .
  ;   |  ; \ ; | |    :     | /___/ \ |    ' '
  |   :  | ; | ' ;    |.';  ; ;   \  \;      :
  .   |  ' ' ' : `----'  |  |  \   ;  `      |
  '   ;  \; /  |     '   :  ;   .   \    .\  ;
   \   \  ',  /      |   |  '    \   \   ' \ |
    ;   :    /       '   :  |     :   '  |--"
     \   \ .'        ;   |.'       \   \ ;
  www. `---` ver     '---' he       '---" ire.org


Welcome to OverTheWire!

If you find any problems, please report them to the #wargames channel on
discord or IRC.

--[ Playing the games ]--

  This machine might hold several wargames.
  If you are playing "somegame", then:

    * USERNAMES are somegame0, somegame1, ...
    * Most LEVELS are stored in /somegame/.
    * PASSWORDS for each level are stored in /etc/somegame_pass/.

  Write-access to homedirectories is disabled. It is advised to create a
  working directory with a hard-to-guess name in /tmp/.  You can use the
  command "mktemp -d" in order to generate a random and hard to guess
  directory in /tmp/.  Read-access to both /tmp/ is disabled and to /proc
  restricted so that users cannot snoop on eachother. Files and directories
  with easily guessable or short names will be periodically deleted! The /tmp
  directory is regularly wiped.
  Please play nice:

    * don't leave orphan processes running
    * don't leave exploit-files laying around
    * don't annoy other players
    * don't post passwords or spoilers
    * again, DONT POST SPOILERS!
      This includes writeups of your solution on your blog or website!

--[ Tips ]--

  This machine has a 64bit processor and many security-features enabled
  by default, although ASLR has been switched off.  The following
  compiler flags might be interesting:

    -m32                    compile for 32bit
    -fno-stack-protector    disable ProPolice
    -Wl,-z,norelro          disable relro

  In addition, the execstack tool can be used to flag the stack as
  executable on ELF binaries.

  Finally, network-access is limited for most levels by a local
  firewall.

--[ Tools ]--

 For your convenience we have installed a few useful tools which you can find
 in the following locations:

    * gef (https://github.com/hugsy/gef) in /opt/gef/
    * pwndbg (https://github.com/pwndbg/pwndbg) in /opt/pwndbg/
    * gdbinit (https://github.com/gdbinit/Gdbinit) in /opt/gdbinit/
    * pwntools (https://github.com/Gallopsled/pwntools)
    * radare2 (http://www.radare.org/)

--[ More information ]--

  For more information regarding individual wargames, visit
  http://www.overthewire.org/wargames/

  For support, questions or comments, contact us on discord or IRC.

  Enjoy your stay!

bandit14@bandit:~$

*So sánh sự khác nhau giữa việc sử dụng password và private key
    **Password: User nhập password, password được mã hóa được truyền qua mạng và server so sánh với hash mật khẩu được lưu ở server
    (rất dễ bị hack và lộ mật khẩu)
    **Private key: User sử dụng file private key, 'chữ ký đại diện' của private key sẽ được truyền qua mạng và server khớp chữ ký với public key được lưu
    (khi bị hack chỉ lấy được 'chữ ký đại diện' chứ không phải private key mở khóa)

#BANDIT LEVEL 14

*Yêu cầu của level này là kết nối đến 1 cổng của máy từ xa
Trong đề có gợi ý là kết nối đến port 30000 trên localhost
Sử dụng nc hoặc telnet để kết nối đến cổng 30000 trên localhost nhưng muốn kết nối cần có password của level 14
Trong gợi ý level 13 có nhắc đến password level 14 được đọc bằng đường dẫn tuyệt đối
bandit14@bandit:~$ cat /etc/bandit_pass/bandit14
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
bandit14@bandit:~$ nc localhost 30000
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
Correct!
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7

bandit14@bandit:~$ telnet localhost 30000
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
Correct!
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7

Connection closed by foreign host.

#BANDIT LEVEL 15

*Kết nối đến port 30001 trên localhost bằng SSL/TLS -> Sử dụng công cụ openssl s_client
s_client là một công cụ trong openssl, đóng vai trò kết nối với cổng có mã hóa đọc nội dung được mã hóa
Sử dụng password của level 14 để mở password level 15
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
No client certificate CA names sent
Peer signing digest: SHA256
Peer signature type: rsa_pss_rsae_sha256
Negotiated TLS1.3 group: X25519MLKEM768
---
SSL handshake has read 3191 bytes and written 1613 bytes
Verification error: self-signed certificate
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Protocol: TLSv1.3
Server public key is 4096 bit
This TLS version forbids renegotiation.
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 18 (self-signed certificate)
---
---
Post-Handshake New Session Ticket arrived:
SSL-Session:
    Protocol  : TLSv1.3
    Cipher    : TLS_AES_256_GCM_SHA384
    Session-ID: 51ADAA2F8CF9C73EC07E1DA5F13D2E4DD0616A16A5F85809E338FEDE375EDECC
    Session-ID-ctx: 
    Resumption PSK: C8692845DAC44950B2870688AEF7C94140C556ED5AA5C3E0C1C94371616EE26AF9EA4044B5488CC779C1E5917B5E3B0C
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 300 (seconds)
    TLS session ticket:
    0000 - f9 41 37 d9 12 92 b2 c8-98 a0 74 dc 5f 81 61 4f   .A7.......t._.aO
    0010 - 78 78 35 83 25 4d 32 f1-9d 15 ef 47 ff b5 2b 10   xx5.%M2....G..+.
    0020 - 1b 53 cc 76 84 94 72 13-86 58 a2 77 dd 34 92 98   .S.v..r..X.w.4..
    0030 - bd b0 e8 a4 86 70 53 e1-9a 2a 13 89 bb 19 e0 5e   .....pS..*.....^
    0040 - 2f 51 d1 34 2f 30 17 2c-eb 39 84 ed f8 6a e8 83   /Q.4/0.,.9...j..
    0050 - 08 95 ba fb 10 34 55 7c-41 5d a1 ac 7a 94 27 7f   .....4U|A]..z.'.
    0060 - 14 0e 63 b0 5c e3 8e b8-2b 67 4f 2c 51 f4 69 df   ..c.\...+gO,Q.i.
    0070 - f0 e0 b5 86 cf a8 3e 63-01 85 f9 64 a7 b1 df 22   ......>c...d..."
    0080 - 55 24 2f 7e ca fc f1 af-4b 32 33 d7 76 07 84 2b   U$/~....K23.v..+
    0090 - 50 6a 28 71 da 38 a8 fd-ac ba 0f 25 5c 62 32 94   Pj(q.8.....%\b2.
    00a0 - 55 83 c8 12 b6 c4 6d c1-55 25 a1 e1 39 2a 10 8b   U.....m.U%..9*..
    00b0 - 55 c3 9a 9d ae 9b 0d f9-e1 af 9a 23 7a 40 af 94   U..........#z@..
    00c0 - 69 5e 88 84 a5 b1 a2 74-d1 3a 90 04 21 25 a2 c5   i^.....t.:..!%..
    00d0 - d2 76 2c 13 21 51 a5 6e-87 ee cb ce 30 de 42 ab   .v,.!Q.n....0.B.

    Start Time: 1797664204
    Timeout   : 7200 (sec)
    Verify return code: 18 (self-signed certificate)
    Extended master secret: no
    Max Early Data: 0
---
read R BLOCK
---
Post-Handshake New Session Ticket arrived:
SSL-Session:
    Protocol  : TLSv1.3
    Cipher    : TLS_AES_256_GCM_SHA384
    Session-ID: 4EFF19C85B302047A73C8F38AC56D34918938E67AE611513B6071815B447DE5B
    Session-ID-ctx: 
    Resumption PSK: 3CB89D2C5298BDD92462470DF089948876FBD31FCC14CD63B56028DF56C427EB184306706F89A075529A2F1B86319136
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 300 (seconds)
    TLS session ticket:
    0000 - f9 41 37 d9 12 92 b2 c8-98 a0 74 dc 5f 81 61 4f   .A7.......t._.aO
    0010 - 40 2c bb e1 ad fd c5 b0-35 47 33 d3 61 16 2f 28   @,......5G3.a./(
    0020 - 3f 9d c3 df d2 a5 22 78-d4 4b 62 53 44 39 e3 1f   ?....."x.KbSD9..
    0030 - bc 88 e6 d7 76 0c b0 d7-8e b8 e4 78 b3 75 a6 83   ....v......x.u..
    0040 - 5d 2c 90 92 61 dc 96 8b-f3 01 e7 d8 fa cb b9 3b   ],..a..........;
    0050 - f0 5f b8 73 95 ff a4 8b-bb 03 c3 ca 7d 13 7d cd   ._.s........}.}.
    0060 - ec d9 a0 b5 6e 19 0c a6-5c 55 e1 a9 4b 91 27 10   ....n...\U..K.'.
    0070 - 0d d7 87 a9 ed 1f ef bf-50 ac fa da 00 a1 cb 71   ........P......q
    0080 - 1f 21 e9 0f bd ce 94 9e-30 1e 87 ca 63 58 32 24   .!......0...cX2$
    0090 - 16 28 2b 86 17 6d 9a 39-bd a0 df 64 12 ef d6 87   .(+..m.9...d....
    00a0 - 81 02 7d 95 0f 52 4b b1-55 e5 7b bd af f6 81 a8   ..}..RK.U.{.....
    00b0 - 09 cd 7a 39 97 ca 49 2d-88 34 b4 db 8f 63 03 ed   ..z9..I-.4...c..
    00c0 - cd 7a 2a 9a 1c 51 c9 53-5a be 81 17 13 cc b5 f8   .z*..Q.SZ.......
    00d0 - 13 aa b3 55 d6 e5 81 52-d5 3a 2b e1 a9 28 64 d5   ...U...R.:+..(d.

    Start Time: 1797664204
    Timeout   : 7200 (sec)
    Verify return code: 18 (self-signed certificate)
    Extended master secret: no
    Max Early Data: 0
---
read R BLOCK
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
Correct!
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V

closed

#BANDIT LEVEL 16

*Đề gợi ý trong port 31000 - 32000 sẽ có máy chủ đang lắng nghe và hỗ trợ SSL/TLS
Dò các port từ 31000 - 32000 và kiểm tra phiên bản của port xem có hỗ trợ SSL/TLS hay không?
nmap -sV hỗ trợ dò và kiểm tra
bandit16@bandit:~$ nmap -sV -p 31000-32000 localhost
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-19 09:10 +0000
Stats: 0:00:22 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 0.00% done
Stats: 0:01:42 elapsed; 0 hosts completed (1 up), 1 undergoing Service Scan
Service scan Timing: About 80.00% done; ETC: 09:12 (0:00:26 remaining)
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
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port31790-TCP:V=7.98%T=SSL%I=7%D=12/19%Time=6B2649FF%P=x86_64-pc-linux-
SF:gnu%r(GenericLines,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20c
SF:urrent\x20password\.\n")%r(GetRequest,32,"Wrong!\x20Please\x20enter\x20
SF:the\x20correct\x20current\x20password\.\n")%r(HTTPOptions,32,"Wrong!\x2
SF:0Please\x20enter\x20the\x20correct\x20current\x20password\.\n")%r(RTSPR
SF:equest,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20current\x20pa
SF:ssword\.\n")%r(Help,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20
SF:current\x20password\.\n")%r(FourOhFourRequest,32,"Wrong!\x20Please\x20e
SF:nter\x20the\x20correct\x20current\x20password\.\n")%r(LPDString,32,"Wro
SF:ng!\x20Please\x20enter\x20the\x20correct\x20current\x20password\.\n")%r
SF:(SIPOptions,32,"Wrong!\x20Please\x20enter\x20the\x20correct\x20current\
SF:x20password\.\n");

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 122.89 seconds

*Có 2 cổng 31518 và 31790 là hỗ trọ SSL nhưng khác nhau ở echo và unknown
echo: vọng lại khi thăm dò
unknown: im lặng khi thăm dò -> Kiểm tra ssl/unknown
bandit16@bandit:~$ ncat --ssl localhost 31790
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
Correct!
-----BEGIN OPENSSH PRIVATE KEY-----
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
-----END OPENSSH PRIVATE KEY-----
Unable to create directory /home/bandit16/.local/share/nano/: No such file or directory
It is required for saving/loading search history or cursor positions.

*Cổng này chứa private key thì áp dụng tương tự private key đã được học ở level 13
Tạo file -> Cop nội dung private key vào file -> tải file về -> Cấp quyền -> Kết nối private key với level 17
┌──(kali㉿kali)-[~]
└─$ scp -P 2220 bandit16@bandit.labs.overthewire.org:/tmp/tmp.privatekey/key.private .
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit16@bandit.labs.overthewire.org's password: 
key.private
┌──(kali㉿kali)-[~]
└─$ chmod 600 key.private   
                                                                                                                                                                            
┌──(kali㉿kali)-[~]
└─$ ssh -i key.private -p 2220 bandit17@bandit.labs.overthewire.org
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1

      ,----..            ,----,          .---.
     /   /   \         ,/   .`|         /. ./|
    /   .     :      ,`   .'  :     .--'.  ' ;
   .   /   ;.  \   ;    ;     /    /__./ \ : |
  .   ;   /  ` ; .'___,/    ,' .--'.  '   \' .
  ;   |  ; \ ; | |    :     | /___/ \ |    ' '
  |   :  | ; | ' ;    |.';  ; ;   \  \;      :
  .   |  ' ' ' : `----'  |  |  \   ;  `      |
  '   ;  \; /  |     '   :  ;   .   \    .\  ;
   \   \  ',  /      |   |  '    \   \   ' \ |
    ;   :    /       '   :  |     :   '  |--"
     \   \ .'        ;   |.'       \   \ ;
  www. `---` ver     '---' he       '---" ire.org


Welcome to OverTheWire!

If you find any problems, please report them to the #wargames channel on
discord or IRC.

--[ Playing the games ]--

  This machine might hold several wargames.
  If you are playing "somegame", then:

    * USERNAMES are somegame0, somegame1, ...
    * Most LEVELS are stored in /somegame/.
    * PASSWORDS for each level are stored in /etc/somegame_pass/.

  Write-access to homedirectories is disabled. It is advised to create a
  working directory with a hard-to-guess name in /tmp/.  You can use the
  command "mktemp -d" in order to generate a random and hard to guess
  directory in /tmp/.  Read-access to both /tmp/ is disabled and to /proc
  restricted so that users cannot snoop on eachother. Files and directories
  with easily guessable or short names will be periodically deleted! The /tmp
  directory is regularly wiped.
  Please play nice:

    * don't leave orphan processes running
    * don't leave exploit-files laying around
    * don't annoy other players
    * don't post passwords or spoilers
    * again, DONT POST SPOILERS!
      This includes writeups of your solution on your blog or website!

--[ Tips ]--

  This machine has a 64bit processor and many security-features enabled
  by default, although ASLR has been switched off.  The following
  compiler flags might be interesting:

    -m32                    compile for 32bit
    -fno-stack-protector    disable ProPolice
    -Wl,-z,norelro          disable relro

  In addition, the execstack tool can be used to flag the stack as
  executable on ELF binaries.

  Finally, network-access is limited for most levels by a local
  firewall.

--[ Tools ]--

 For your convenience we have installed a few useful tools which you can find
 in the following locations:

    * gef (https://github.com/hugsy/gef) in /opt/gef/
    * pwndbg (https://github.com/pwndbg/pwndbg) in /opt/pwndbg/
    * gdbinit (https://github.com/gdbinit/Gdbinit) in /opt/gdbinit/
    * pwntools (https://github.com/Gallopsled/pwntools)
    * radare2 (http://www.radare.org/)

--[ More information ]--

  For more information regarding individual wargames, visit
  http://www.overthewire.org/wargames/

  For support, questions or comments, contact us on discord or IRC.

  Enjoy your stay!

bandit17@bandit:

#BANDIT LEVEL 17

*Có 2 file passwords new và old, cần tìm sự khác biệt giữa 2 file xem password nào được chỉnh sửa
tìm dòng chứa password được chỉnh sửa ở file new -> password để sang level 18
bandit17@bandit:~$ diff passwords.new passwords.old
42c42
< OQxXZjELndr90zuhOTDYBEomI0SZITXI
---
> 1WJHmb0k7TH4piWp9Pd0lsruErLQZrR9
bandit17@bandit:~$ cat passwords.new | grep 'OQxXZjELndr90zuhOTDYBEomI0SZITXI'
OQxXZjELndr90zuhOTDYBEomI0SZITXI

#BANDIT LEVEL 18

*Kết nối vào máy chủ như bình thường
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit18@bandit.labs.overthewire.org               
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit18@bandit.labs.overthewire.org's password: 

      ,----..            ,----,          .---.
     /   /   \         ,/   .`|         /. ./|
    /   .     :      ,`   .'  :     .--'.  ' ;
   .   /   ;.  \   ;    ;     /    /__./ \ : |
  .   ;   /  ` ; .'___,/    ,' .--'.  '   \' .
  ;   |  ; \ ; | |    :     | /___/ \ |    ' '
  |   :  | ; | ' ;    |.';  ; ;   \  \;      :
  .   |  ' ' ' : `----'  |  |  \   ;  `      |
  '   ;  \; /  |     '   :  ;   .   \    .\  ;
   \   \  ',  /      |   |  '    \   \   ' \ |
    ;   :    /       '   :  |     :   '  |--"
     \   \ .'        ;   |.'       \   \ ;
  www. `---` ver     '---' he       '---" ire.org


Welcome to OverTheWire!

If you find any problems, please report them to the #wargames channel on
discord or IRC.

--[ Playing the games ]--

  This machine might hold several wargames.
  If you are playing "somegame", then:

    * USERNAMES are somegame0, somegame1, ...
    * Most LEVELS are stored in /somegame/.
    * PASSWORDS for each level are stored in /etc/somegame_pass/.

  Write-access to homedirectories is disabled. It is advised to create a
  working directory with a hard-to-guess name in /tmp/.  You can use the
  command "mktemp -d" in order to generate a random and hard to guess
  directory in /tmp/.  Read-access to both /tmp/ is disabled and to /proc
  restricted so that users cannot snoop on eachother. Files and directories
  with easily guessable or short names will be periodically deleted! The /tmp
  directory is regularly wiped.
  Please play nice:

    * don't leave orphan processes running
    * don't leave exploit-files laying around
    * don't annoy other players
    * don't post passwords or spoilers
    * again, DONT POST SPOILERS!
      This includes writeups of your solution on your blog or website!

--[ Tips ]--

  This machine has a 64bit processor and many security-features enabled
  by default, although ASLR has been switched off.  The following
  compiler flags might be interesting:

    -m32                    compile for 32bit
    -fno-stack-protector    disable ProPolice
    -Wl,-z,norelro          disable relro

  In addition, the execstack tool can be used to flag the stack as
  executable on ELF binaries.

  Finally, network-access is limited for most levels by a local
  firewall.

--[ Tools ]--

 For your convenience we have installed a few useful tools which you can find
 in the following locations:

    * gef (https://github.com/hugsy/gef) in /opt/gef/
    * pwndbg (https://github.com/pwndbg/pwndbg) in /opt/pwndbg/
    * gdbinit (https://github.com/gdbinit/Gdbinit) in /opt/gdbinit/
    * pwntools (https://github.com/Gallopsled/pwntools)
    * radare2 (http://www.radare.org/)

--[ More information ]--

  For more information regarding individual wargames, visit
  http://www.overthewire.org/wargames/

  For support, questions or comments, contact us on discord or IRC.

  Enjoy your stay!

Byebye !
Connection to bandit.labs.overthewire.org closed.

*Có ai đó đã sửa nội dung file để khi đăng nhập vào sẽ đóng luôn
Gợi ý đề bài là password trong file readme nằm ở thư mục chính
-> Nên không cố đăng nhập vào để đọc file như bình thường mà đăng nhập và đọc thẳng luôn nội dung file trong cùng 1 câu lệnh
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit18@bandit.labs.overthewire.org "cat /home/bandit18/readme"
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit18@bandit.labs.overthewire.org's password: 
KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI

#BANDIT LEVEL 19

*Khi liệt kê danh sách các file, có 1 file khác so với bình thường
bandit19@bandit:~$ ls -la
total 36
drwxr-xr-x   2 root     root      4096 Oct 25 13:37 .
drwxr-xr-x 150 root     root      4096 Oct 25 13:40 ..
-rw-r--r--   1 root     root       220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root     root      3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root     root       807 Feb 13  2026 .profile
-rwsr-x---   1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do

*File bandit20-do cho phép khi ai đó chạy file thì chương trình chạy sẽ có quyền của chủ file (setuid)
-> Khi chạy bandit20-do thì chương trình chạy sẽ có quyền chạy của chủ file là bandit20
Gợi ý password trong đường dẫn tuyệt đối /etc/bandit_pass nên đọc nội dung file với quyền của bandit20
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA

#BANDIT LEVEL 20

*Trong gợi ý, có tệp setuid, sử dụng tệp để kết nối đến chính localhost của máy và cần đọc dòng password
ở level 20 thì mới có thể truyền password level 21
-> Cần mở và hoạt động song song 2 terminal để vừa chạy password, vừa check password
-> Sử dụng công cụ tmux, chia thành 2 cửa sổ terminal trong cùng 1 phiên mở terminal
1 bên sử dụng ncat -l <port>: chờ kết nối và cấp password level 20
còn lại sử dụng ./suconnect <port>: kết nối với bên đã mở cổng và check password, đúng thì đưa ra password level kế tiếp
bandit20@bandit:~$ ncat -l 1234                                                               │bandit20@bandit:~$ ./suconnect 1234
4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA                                                              │Read: 4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA
bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY                                                              │Password matches, sending next password
