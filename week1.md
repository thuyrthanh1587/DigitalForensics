# Bandit Wargame - Week 1

## BANDIT LEVEL 0

Xem nhanh cú pháp và các câu lệnh ssh

```text
┌──(kali㉿kali)-[~]
└─$ ssh --help                                                                    
unknown option -- -
usage: ssh [-46AaCfGgKkMNnqsTtVvXxYy] [-B bind_interface] [-b bind_address]
           [-c cipher_spec] [-D [bind_address:]port] [-E log_file]
           [-e escape_char] [-F configfile] [-I pkcs11] [-i identity_file]
           [-J destination] [-L address] [-l login_name] [-m mac_spec]
           [-O ctl_cmd] [-o option] [-P tag] [-p port] [-R address]
           [-S ctl_path] [-W host:port] [-w local_tun[:remote_tun]]
           destination [command [argument ...]]
       ssh [-Q query_option]
```

Login đến bandit0 tại cổng xxxx

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p <port> <username>@<host>
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit0@bandit.labs.overthewire.org's password: 
```

Liệt kê file

```text
bandit0@bandit:~$ ls
readme
```

Đọc toàn bộ nội dung file

```text
bandit0@bandit:~$ cat readme
Congratulations on your first steps into the bandit game!!
Please make sure you have read the rules at https://overthewire.org/rules/
If you are following a course, workshop, walkthrough or other educational activity,
please inform the instructor about the rules as well and encourage them to
contribute to the OverTheWire community so we can keep these games free!

The password you are looking for is: 6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR
```

Logout khỏi server

```text
bandit0@bandit:~$ exit
logout
Connection to bandit.labs.overthewire.org closed.
```

Hiểu được cách login một máy chủ từ xa bằng ssh, một số thao tác cơ bản như kiểm tra file, đọc nội dung trong file.

## BANDIT LEVEL 1

Tiếp tục đăng nhập vào bandit1 với mật khẩu đã lấy được ở bandit0

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit1@bandit.labs.overthewire.org
                         _                     _ _ _   
                        | |__   __ _ _ __   __| (_) |_ 
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_ 
                        |_.__/ \__,_|_| |_|\__,_|_|\__|
                                                       

                      This is an OverTheWire game server. 
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit1@bandit.labs.overthewire.org's password: 
```

Liệt kê tất cả các file, kể cả thư mục

```text
bandit1@bandit:~$ ls -la
total 24
-rw-r-----   1 bandit2 bandit1   33 Oct 25 13:37 -
drwxr-xr-x   2 root    root    4096 Oct 25 13:37 .
drwxr-xr-x 150 root    root    4096 Oct 25 13:40 ..
-rw-r--r--   1 root    root     220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root    root    3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root    root     807 Feb 13  2026 .profile
```

Khi phát hiện có thể password ở file - nhưng khi đọc nội dung file thì terminal sẽ tiếp tục chờ lệnh từ bàn phím vì terminal sẽ hiểu - không phải là một file

```text
bandit1@bandit:~$ cat -
```

Thử đọc file bằng cách thêm ../ vào trước nhưng không được, thử bằng cách ./

```text
bandit1@bandit:~$ cat ../-
cat: ../-: No such file or directory
bandit1@bandit:~$ cat ./-
PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
```

Cách đọc tên file chỉ có "-" là ./-  
. là chỉ thư mục hiện tại, / là để phân cách giữa thư mục và file, - là tên file đang cần đọc

## BANDIT LEVEL 2

Tiếp tục đăng nhập vào bandit2 với mật khẩu lấy được từ bandit1

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit2@bandit.labs.overthewire.org
```

Liệt kê tất cả các file, kể cả thư mục để tìm kiếm password liên quan đến bandit3

```text
bandit2@bandit:~$ ls -la
total 24
-rw-r-----   1 bandit3 bandit2   33 Oct 25 13:37 --spaces in this filename--
drwxr-xr-x   2 root    root    4096 Oct 25 13:37 .
drwxr-xr-x 150 root    root    4096 Oct 25 13:40 ..
-rw-r--r--   1 root    root     220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root    root    3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root    root     807 Feb 13  2026 .profile
```

Áp dụng từ bandit1 là dùng ./ trước tên file, thử với ./--spaces in thí filename-- thì terminal hiện là đọc từng tên file bị ngăn cách bởi spaces

```text
bandit2@bandit:~$ cat ./--spaces in this filename--
cat: ./--spaces: No such file or directory
cat: in: No such file or directory
cat: this: No such file or directory
cat: filename--: No such file or directory
```

Tra mạng thì có hướng dẫn dùng backslash (\\) với vai trò là thông báo ký tự đằng sau là một ký tự bình thường,  
không phải ký tự đặc biệt (escape character)

```text
bandit2@bandit:~$ cat ./--spaces\ in\ this\ filename--
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
```

Còn một cách khác là dùng ngoặc kép "", cũng thử với file chứa spaces

```text
bandit2@bandit:~$ cat ./"--spaces in this filename--"
7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME
```

Sau bandit2, có thể sử dụng backslash (\\) hoặc dấu ngoặc kép "" khi muốn đọc nội dung file chứa spaces vì  
backslash sẽ thông báo đằng sau là một ký tự thường, còn "" sẽ chỉ dẫn cho shell về file sẽ được đọc nội dung.

## BANDIT LEVEL 3

Tiếp tục đăng nhập bandit3

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220  bandit3@bandit.labs.overthewire.org
```

Liệt kê tất cả các file, kể cả thư mục

```text
bandit3@bandit:~$ ls -la
total 24
drwxr-xr-x   3 root root 4096 Oct 25 13:37 .
drwxr-xr-x 150 root root 4096 Oct 25 13:40 ..
-rw-r--r--   1 root root  220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root root 3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root root  807 Feb 13  2026 .profile
drwxr-xr-x   2 root root 4096 Oct 25 13:37 inhere
```

Ta thấy ở file inhere, cột đầu có ký tự "d" nghĩa là ỉnhere là một thư mục (directory), có thể bên trong sẽ chứa  
password liên quan đến bandit4

Di chuyển vào thư mục inhere và liệt kê tất cả các file hiện có trong inhere

```text
bandit3@bandit:~$ cd inhere/
bandit3@bandit:~/inhere$ ls
bandit3@bandit:~/inhere$ ls -la
total 12
drwxr-xr-x 2 root    root    4096 Oct 25 13:37 .
drwxr-xr-x 3 root    root    4096 Oct 25 13:37 ..
-rw-r----- 1 bandit4 bandit3   33 Oct 25 13:37 ...Hiding-From-You
```

Đã thấy dấu hiệu có liên quan đến bandit4, đọc nội dung file

```text
bandit3@bandit:~/inhere$ cat ./...Hiding-From-You
xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
```

Như vậy, password không chỉ nằm trong file hiện ra trước mắt mà còn có thể bị giấu sâu trong  
các thư mục, cần phải truy cập sâu hơn vào các thư mục ẩn để tìm kiếm password.

## BANDIT LEVEL 4

Kết nối vào máy chủ

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit4@bandit.labs.overthewire.org 
```

Liệt kê tất cả các file, kể cả thư mục

```text
bandit4@bandit:~$ ls -la
total 24
drwxr-xr-x   3 root root 4096 Oct 25 13:37 .
drwxr-xr-x 150 root root 4096 Oct 25 13:40 ..
-rw-r--r--   1 root root  220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root root 3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root root  807 Feb 13  2026 .profile
drwxr-xr-x   2 root root 4096 Oct 25 13:37 inhere
```

Tiếp tục là nhìn thấy thư mục inhere, truy cập vào inhere và liệt kê các file

```text
bandit4@bandit:~$ cd inhere/
bandit4@bandit:~/inhere$ ls -la
total 48
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file00
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file01
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file02
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file03
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file04
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file05
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file06
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file07
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file08
-rw-r----- 1 bandit5 bandit4   33 Oct 25 13:37 -file09
drwxr-xr-x 2 root    root    4096 Oct 25 13:37 .
drwxr-xr-x 3 root    root    4096 Oct 25 13:37 ..
```

Thử đọc nội dung của file bất kỳ nào đó, ví dụ -file00

```text
bandit4@bandit:~/inhere$ cat ./-file00
�A�s�2�Y3�^Ȝ�yT�        ��ڢ�W� ݡ�bandit4@bandit:~/inhere$
```

Nhận thấy nội dung file có điều khác so với các password đã tìm thấy trước đây, thử với 1 file khác, ví dụ -file01

```text
bandit4@bandit:~/inhere$ cat ./-file01
����f�Gy���}��nS��2����[abandit4@bandit:~/inhere$
```

Thấy vẫn có điều bất thường, xem ở đề còn có các lệnh khác như file

```text
bandit4@bandit:~/inhere$ file --help
Usage: file [OPTION...] [FILE...]
Determine type of FILEs.

      --help                 display this help and exit
  -v, --version              output version information and exit
  -m, --magic-file LIST      use LIST as a colon-separated list of magic
                               number files
  -z, --uncompress           try to look inside compressed files
  -Z, --uncompress-noreport  only print the contents of compressed files
  -b, --brief                do not prepend filenames to output lines
  -c, --checking-printout    print the parsed form of the magic file, use in
                               conjunction with -m to debug a new magic file
                               before installing it
  -e, --exclude TEST         exclude TEST from the list of test to be
                               performed for file. Valid tests are:
                               apptype, ascii, cdf, compress, csv, elf,
                               encoding, soft, tar, json, simh,
                               text, tokens
      --exclude-quiet TEST   like exclude, but ignore unknown tests
  -f, --files-from FILE      read the filenames to be examined from FILE
  -F, --separator STRING     use string as separator instead of `:'
  -i, --mime                 output MIME type strings (--mime-type and
                               --mime-encoding)
      --apple                output the Apple CREATOR/TYPE
      --extension            output a slash-separated list of extensions
      --mime-type            output the MIME type
      --mime-encoding        output the MIME encoding
  -k, --keep-going           don't stop at the first match
  -l, --list                 list magic strength
  -L, --dereference          follow symlinks (default if POSIXLY_CORRECT is set)
  -h, --no-dereference       don't follow symlinks (default if POSIXLY_CORRECT is not set) (default)
  -n, --no-buffer            do not buffer output
  -N, --no-pad               do not pad output
  -0, --print0               terminate filenames with ASCII NUL
  -p, --preserve-date        preserve access times on files
  -P, --parameter            set file engine parameter limits
                                   bytes 7340032 max bytes to look inside file
                               elf_notes     256 max ELF notes processed
                               elf_phnum    2048 max ELF prog sections processed
                               elf_shnum   32768 max ELF sections processed
                               elf_shsize 134217728 max ELF section size
                                encoding   65536 max bytes to scan for encoding
                                   indir      50 recursion limit for indirection
                                    name     100 use limit for name/use magic
                                   regex    8192 length limit for REGEX searches
                                 magwarn      64 maximum number of magic warnings
  -r, --raw                  don't translate unprintable chars to \ooo
  -s, --special-files        treat special (block/char devices) files as
                             ordinary ones
  -S, --no-sandbox           disable system call sandboxing
  -C, --compile              compile file specified by -m
  -d, --debug                print debugging messages

Report bugs to https://bugs.astron.com/
```

Sau khi đọc các chức năng của file, thấy có file -f \<ten\_file\> là đọc danh sách  
tên file có trong 1 file

```text
bandit4@bandit:~/inhere$ file -f ./*
\346A\340s\3032\021\376Y3\361^\005Ȝ\251\024yT\247\011\262\214ڢ\213W\017\207 ݡ\223: cannot open `\346A\340s\3032\021\376Y3\361^\005\310\234\251\024yT\247\011\262\214\332\242\213W\017\207 \335\241\223' (No such file or directory)
./-file01: data
./-file02: Non-ISO extended-ASCII text, with NEL line terminators, with escape sequences
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: Non-ISO extended-ASCII text, with no line terminators
```

Thấy có một dùng lạ ở đầu trước khi mở rộng danh sách các file, thử bỏ -f đi, chỉ dùng mỗi file ./\*

```text
bandit4@bandit:~/inhere$ file ./*
./-file00: data
./-file01: data
./-file02: Non-ISO extended-ASCII text, with NEL line terminators, with escape sequences
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: Non-ISO extended-ASCII text, with no line terminators
```

Tra mạng để so sánh giữa file -f \<ten\_file\> và file ./\*  
\-f: đọc các tên file có trong 1 file có sẵn  
file ./\*: kiểm tra loại của tất cả các file có trong thư mục hiện tại

Khi thấy sự khác biệt trong 3 file 02, 07, 09 thì đọc nội dung mỗi file để tìm hiểu sâu hơn

```text
bandit4@bandit:~/inhere$ cat ./-file02
�����f  kK����Vʁ�3)��h�,����c��bandit4@bandit:~/inhere$ cat ./-file07
6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
bandit4@bandit:~/inhere$ cat ./-file09
ÿ@ЬD^V�H�<qQ[Q�΄����6:�
                       ���}bandit4@bandit:~/inhere$ 
```

Hiểu được file: xác định loại file thực sự là gì  
Có thể có nhiều tên file giống tên file chúng ta cần tìm,  
nhưng việc xác định loại file sẽ rút ngắn thời gian tìm kiếm file.

## BANDIT LEVEL 5

Tiếp tục kết nối

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit5@bandit.labs.overthewire.org
```

Liệt kê danh sách các file hiện có

```text
bandit5@bandit:~$ ls -la
total 24
drwxr-xr-x   3 root root    4096 Oct 25 13:37 .
drwxr-xr-x 150 root root    4096 Oct 25 13:40 ..
-rw-r--r--   1 root root     220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root root    3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root root     807 Feb 13  2026 .profile
drwxr-x---  22 root bandit5 4096 Oct 25 13:37 inhere
```

Truy cập vào thư mục inhere và liệt kê danh sách file hiện có trong thư mục

```text
bandit5@bandit:~$ cd inhere/
bandit5@bandit:~/inhere$ ls -la
total 88
drwxr-x--- 22 root bandit5 4096 Oct 25 13:37 .
drwxr-xr-x  3 root root    4096 Oct 25 13:37 ..
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere00
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere01
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere02
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere03
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere04
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere05
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere06
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere07
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere08
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere09
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere10
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere11
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere12
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere13
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere14
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere15
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere16
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere17
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere18
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 maybehere19
```

Phát hiện có rất nhiều thư mục con trong inhere, việc truy cập từng thư mục  
sẽ tốn rất nhiều thời gian, thử truy cập sâu vào thư mục maybehere00 và áp dụng các lệnh ở level 4

```text
bandit5@bandit:~/inhere$ cd maybehere00
bandit5@bandit:~/inhere/maybehere00$ ls -la
total 72
-rwxr-x---  1 root bandit5 1039 Oct 25 13:37 -file1
-rw-r-----  1 root bandit5 9388 Oct 25 13:37 -file2
-rwxr-x---  1 root bandit5 7378 Oct 25 13:37 -file3
drwxr-x---  2 root bandit5 4096 Oct 25 13:37 .
drwxr-x--- 22 root bandit5 4096 Oct 25 13:37 ..
-rwxr-x---  1 root bandit5  551 Oct 25 13:37 .file1
-rw-r-----  1 root bandit5 7836 Oct 25 13:37 .file2
-rwxr-x---  1 root bandit5 4802 Oct 25 13:37 .file3
-rwxr-x---  1 root bandit5 6118 Oct 25 13:37 spaces file1
-rw-r-----  1 root bandit5 6850 Oct 25 13:37 spaces file2
-rwxr-x---  1 root bandit5 1915 Oct 25 13:37 spaces file3

bandit5@bandit:~/inhere/maybehere00$ file ./*
./-file1:       ASCII text, with very long lines (1038)
./-file2:       ASCII text, with very long lines (9387)
./-file3:       OpenPGP Secret Key
./spaces file1: ASCII text, with very long lines (6117)
./spaces file2: ASCII text, with very long lines (6849)
./spaces file3: data

bandit5@bandit:~/inhere/maybehere00$ cat ./-file1
WRswI03L5YXDJ3oVnNL9akOOZciJTjH8ZzqniOAqdfDHUQnxtwk6QOfrFacgVEvhzlY9d0VI0mo05vQYDCWjVMkR9ZVuXVxOVmeizUr4BQyYKaFjcxYoB5BryUBvd45xN2aPOkErEbKHWNnaYOtnbsHkRCiDeQvKm39mU3RUS1dqU4BaNwNmnNQxVqGFDc40UukmwXiuZkzADnNk5YpEYuheTBuIXRefSalkLQkXs7kyxiD0Q24SqEYwZuZ9RVNEuXM64YrIJa8ZPcLDJtdIymipP1clhFLzTtV1Eh7ZjdC17o7bDZKEiD2iQKkp73UmNypnYgxMhbUOLmDpit2dJHbEsiQNNN7kDe2DSBhiBRW3jxCzqJmkPM8bkxIOl4vrjuuZOsD51JgTL9njPrp6EhSciYh0oA9flulzuo2GC3HM0DDK4GoKlpkvmVsDCtJwGCN8Q7aSVdtEWc2JbF5YuhGouWqKdvH6RTMlpO7ETqj5MJAyMZEtfr4jmXEtM5qzQjQuPdbAdoTVb3asp8bONM7yTLq13DRWhxnQYiJXDHcCqxUTbw8AJ4MvUbMJnIahkswv6NJsuWtaoQGuyHzPGAabmrRQNvKtZbwNBfojltOVNjvGDc1IPDE5OsFsR8uCXNQ5SUqmUhtLZgVftqtDD6Mppcj5gaeRXFrqIblkM5W710qcPlQkDKKHeWBpYcpFGr4kQTt0OIrEyPTV49qEhJuE0H8Hip5B8ALvY40O4RqvJyQvvA4eRIkudoLmqh4DGH3JZHIbsLqgWhUbKthMAjpvFnwaXkoMigDzIOJf5BTCJu7gCJRnA6t4mDUFNVSlMbHqGF2t3GrzpqjY4JHhdTvVQcJc898wZSJiCbUvahWtRQkMB21SdFPSQqe7KKAD31TRWt510ncw81yJHtIZaIVIrsIEmc0DLURkLM6NXYp65aVdSJhlPuLHxqzVpEThHutC7h4Ivq6DV2vJz4GCJxP7JYOGMgBDJRydHrI0B93fPZA8JKQlEkHtAsO61c969JEtDdXvgutTg9
```

Xem hướng dẫn trong đề thấy password gồm 3 thuộc tính sau:  
human-readable  
1033 bytes in size  
not executable

Thử tìm hiểu thêm về lệnh du, find được gợi ý ở đề

```text
bandit5@bandit:~/inhere/maybehere00$ du --help
Estimate file space usage

Usage: du [OPTION]... [FILE]...
       du [OPTION]... --files0-from=F

Options:
      --help                 Print help information.
  -a, --all                  write counts for all files, not just directories
  -A, --apparent-size        print apparent sizes, rather than disk usage although the apparent size is usually smaller, it may be larger due to holes in ('sparse') files, internal fragmentation, indirect blocks, and the like
  -B, --block-size <SIZE>    scale sizes by SIZE before printing them. E.g., '-BM' prints sizes in units of 1,048,576 bytes. See SIZE format below.
  -b, --bytes                equivalent to '--apparent-size --block-size=1'
  -c, --total                produce a grand total
  -d, --max-depth <N>        print the total for a directory (or file, with --all) only if it is N or fewer levels below the command line argument;  --max-depth=0 is the same as --summarize
  -h, --human-readable       print sizes in human readable format (e.g., 1K 234M 2G)
      --inodes               list inode usage information instead of block usage like --block-size=1K
  -k                         like --block-size=1K
  -l, --count-links          count sizes many times if hard linked
  -L, --dereference          follow all symbolic links
  -D, --dereference-args     follow only symlinks that are listed on the command line [alias: -H]
  -P, --no-dereference       don't follow any symbolic links (this is the default)
  -m                         like --block-size=1M
  -0, --null                 end each output line with 0 byte rather than newline
  -S, --separate-dirs        do not include size of subdirectories
  -s, --summarize            display only a total for each argument
      --si                   like -h, but use powers of 1000 not 1024
  -x, --one-file-system      skip directories on different file systems
  -t, --threshold <SIZE>     exclude entries smaller than SIZE if positive, or entries greater than SIZE if negative
  -v, --verbose              verbose mode (option not present in GNU/Coreutils)
      --exclude <PATTERN>    exclude files that match PATTERN
  -X, --exclude-from <FILE>  exclude files that match any pattern in FILE
      --files0-from <FILE>   summarize device usage of the NUL-terminated file names specified in file F; if F is -, then read names from standard input
      --time[=<WORD>...]     show time of the last modification of any file in the directory, or any of its subdirectories. If WORD is given, show time as WORD instead of modification time: atime, access, use, ctime, status, birth or
                             creation [possible values: atime, ctime, creation]
      --time-style <STYLE>   show times using style STYLE: full-iso, long-iso, iso, +FORMAT FORMAT is interpreted like 'date'
  -V, --version              Print version

Display values are in units of the first available SIZE from --block-size,
and the DU_BLOCK_SIZE, BLOCK_SIZE and BLOCKSIZE environment variables.
Otherwise, units default to 1024 bytes (or 512 if POSIXLY_CORRECT is set).

SIZE is an integer and optional unit (example: 10M is 10*1024*1024).
Units are K, M, G, T, P, E, Z, Y (powers of 1024) or KB, MB,... (powers
of 1000). Units can be decimal, hexadecimal, octal, binary.

PATTERN allows some advanced exclusions. For example, the following syntaxes
are supported:
? will match only one character
* will match zero or more characters
{a,b} will match a or b

bandit5@bandit:~/inhere/maybehere00$ find --help
Usage: find [-H] [-L] [-P] [-Olevel] [-D debugopts] [path...] [expression]

Default path is the current directory; default expression is -print.
Expression may consist of: operators, options, tests, and actions.

Operators (decreasing precedence; -and is implicit where no others are given):
      ( EXPR )   ! EXPR   -not EXPR   EXPR1 -a EXPR2   EXPR1 -and EXPR2
      EXPR1 -o EXPR2   EXPR1 -or EXPR2   EXPR1 , EXPR2

Positional options (always true):
      -daystart -follow -nowarn -regextype -warn

Normal options (always true, specified before other expressions):
      -depth -files0-from FILE -maxdepth LEVELS -mindepth LEVELS
      -mount -noleaf -xdev -ignore_readdir_race -noignore_readdir_race

Tests (N can be +N or -N or N):
      -amin N -anewer FILE -atime N -cmin N -cnewer FILE -context CONTEXT
      -ctime N -empty -false -fstype TYPE -gid N -group NAME -ilname PATTERN
      -iname PATTERN -inum N -iwholename PATTERN -iregex PATTERN
      -links N -lname PATTERN -mmin N -mtime N -name PATTERN -newer FILE
      -nouser -nogroup -path PATTERN -perm [-/]MODE -regex PATTERN
      -readable -writable -executable
      -wholename PATTERN -size N[bcwkMG] -true -type [bcdpflsD] -uid N
      -used N -user NAME -xtype [bcdpfls]

Actions:
      -delete -print0 -printf FORMAT -fprintf FILE FORMAT -print 
      -fprint0 FILE -fprint FILE -ls -fls FILE -prune -quit
      -exec COMMAND ; -exec COMMAND {} + -ok COMMAND ;
      -execdir COMMAND ; -execdir COMMAND {} + -okdir COMMAND ;

Other common options:
      --help                   display this help and exit
      --version                output version information and exit

Valid arguments for -D:
exec, opt, rates, search, stat, time, tree, all, help
Use '-D help' for a description of the options, or see find(1)

Please see also the documentation at https://www.gnu.org/software/findutils/.
You can report (and track progress on fixing) bugs in the "find"
program via the GNU findutils bug-reporting page at
https://savannah.gnu.org/bugs/?group=findutils or, if
you have no web access, by sending email to <bug-findutils@gnu.org>.
```

Tìm file trong thư mục inhere với các đặc điểm sau là 1033 bytes và không được thực thi

```text
bandit5@bandit:~$ find inhere -type f -size 1033c ! -executable
inhere/maybehere07/.file2
```

\-size 1033c: tìm file có size là 1033 bytes  
! -executable: tìm file không được thực thi (-executable: được thực thi)

Đọc file vừa tìm được bởi lệnh file

```text
bandit5@bandit:~$ cd inhere/
bandit5@bandit:~/inhere$ cd maybehere07/
bandit5@bandit:~/inhere/maybehere07$ cat ./.file2
pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
```

Hiểu được rằng khi biết được các thuộc tính cho trước của 1 file,  
có thể dùng lệnh find để tìm gần chính xác file cần tìm.

## BANDIT LEVEL 6

Kết nối vào máy chủ

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit6@bandit.labs.overthewire.org
```

Liệt kê danh sách các file

```text
bandit6@bandit:~$ ls -la
total 20
drwxr-xr-x   2 root root 4096 Oct 25 13:36 .
drwxr-xr-x 150 root root 4096 Oct 25 13:40 ..
-rw-r--r--   1 root root  220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root root 3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root root  807 Feb 13  2026 .profile
```

Tra mạng, lệnh find không chỉ tìm kiếm được các thuộc tính như  
dung lượng hay có được thực thi hay không, mà find còn tìm kiếm được  
user, group sở hữu

```text
bandit6@bandit:~$ find / -type f -user bandit7 -group bandit6 2>/dev/null -size 33c
/var/lib/dpkg/info/bandit7.password
```

Đây là một đường dẫn tuyệt đối, thì khi đọc cat cần đọc đầy đủ đường dẫn của file

```text
bandit6@bandit:/home$ cat /var/lib/dpkg/info/bandit7.password
Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3
```

Hiểu thêm về chức năng tìm kiếm của find và cách đọc nội dung của đường dẫn tuyệt đối

## BANDIT LEVEL 7

Kết nối vào máy chủ

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit7@bandit.labs.overthewire.org
```

Liệt kê danh sách các file

```text
bandit7@bandit:~$ ls -la
total 4108
drwxr-xr-x   2 root    root       4096 Oct 25 13:37 .
drwxr-xr-x 150 root    root       4096 Oct 25 13:40 ..
-rw-r--r--   1 root    root        220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root    root       3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root    root        807 Feb 13  2026 .profile
-rw-r-----   1 bandit8 bandit7 4184396 Oct 25 13:37 data.txt
```

Trong gợi ý từ đề bài, có gợi ý sử dụng grep, một lệnh tìm kiếm  
các dòng chứa chuỗi hoặc sâu ký tự cần tìm  
Đề cũng có cho gợi ý là password sẽ nằm cạnh key "millionth" nên  
thử dùng grep trong bài

```text
bandit7@bandit:~$ grep "millionth" data.txt
millionth       VR1ljMayciFxbnUokuQmJFw6QC9VKtub
```

Hiểu grep: tìm kiếm dòng chứa sâu ký tự cho trước.  
Phân biệt sự khác nhau giữa find: tìm kiếm file, grep: tìm kiếm dòng

## BANDIT LEVEL 8

Kết nối máy chủ

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit8@bandit.labs.overthewire.org
```

Liệt kê danh sách các file

```text
bandit8@bandit:~$ ls -la
total 56
drwxr-xr-x   2 root    root     4096 Oct 25 13:37 .
drwxr-xr-x 150 root    root     4096 Oct 25 13:40 ..
-rw-r--r--   1 root    root      220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root    root     3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root    root      807 Feb 13  2026 .profile
-rw-r-----   1 bandit9 bandit8 33033 Oct 25 13:37 data.txt
```

Cũng trong gợi ý của bài, có nhắc đến việc password chỉ gồm  
1 dòng duy nhất  
Gợi ý cũng nhắc đến sử dụng sort + uniq để xử lý các dòng trùng nằm liền nhau,  
còn cả giữ lại các dòng chỉ xuất hiện 1 lần

```text
bandit8@bandit:~$ sort data.txt | uniq -u
EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
```

Hiểu được việc sắp xếp các dòng trong 1 file bằng lệnh sort,  
việc loại bỏ các dòng trùng nằm liền nhau và giữ lại dòng chỉ xuất hiện 1 lần bằng lệnh uniq -u

## BANDIT LEVEL 9

Kết nối vào máy chủ

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit9@bandit.labs.overthewire.org
```

Liệt kê danh sách các file

```text
bandit9@bandit:~$ ls -la
total 40
drwxr-xr-x   2 root     root     4096 Oct 25 13:37 .
drwxr-xr-x 150 root     root     4096 Oct 25 13:40 ..
-rw-r--r--   1 root     root      220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root     root     3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root     root      807 Feb 13  2026 .profile
-rw-r-----   1 bandit10 bandit9 19382 Oct 25 13:37 data.txt
```

Trong gợi ý từ đề có nhắc đến password là một chuỗi ký tự dễ đọc đứng sau ====  
Sử dụng lệnh strings để trích ra các chuỗi ký tự dễ đọc từ file chứa password

```text
bandit9@bandit:~$ strings data.txt
Z.|H
*IsU
_WnZ
tv3$Y
y`Y@
fk:@
aAb{
#|bsG
OWCb
'}.0
4LSwe
vLqjp
c]8{
[@fhq-
C(z?U
HKp:D
`=Sc
}7;========== the
$3/y
>RYV
r:+YS
l|-n
G,rD%_
@ttb:
o!2D
`f*
s0q6;
<rOz
cG}RK&
b_cZ
)oO#5
-c=,
\(\(
=9lj
1R7h
pI9d
Xzmb!
CexJ]
6-JycW
GMH@!
NgEU
BIQ7
%4KyMB
O+po
|KK2.
G)IT
fS5`
sf9y    A
$ViS
`f:r]
W;GrGH
y5      C4
daZ-
k0?Z
J,C{
u7FD'
E~*6
fT1<
@ j,~
%1o-
X(Mt
&+E
1d^]6-
========== password
(4K3
ZKbg}z$
0;nQ!
-%N8
9K]|
7O&,
83lW
$ ]w
h@k.
^vx 
;n#*
<aVu
IZJ9^
$B33iH
(!#.
/7c~F
%HjS
R8m}w
Oj(%qy=
)PcYa
        /rG%
========== is
'vHS8,
N,qOK
Wn4y
J[f]"
x KA
R$2-
(U!x.
        2_~#
<Qg 
>dP8
?n:8.Wm
ckL^
YJ"N,
g1aSD
dRfb
'2F@{f
b0'#}
gTvlG.
Nr^\
N.5     ,#
V )8
/\d{
m RI
(0g_3
D]!F
Dm#h
y8R 
        5}@A
;2DD
]-;@
dU5]
M       J`
c53'
iFv9P_
^j^j
>.d+
%)q-1
9u!Dw(
dNLgc
S=/D
=av|
V`Y6DCT,@
+@n@
0=6%J3^7
GdYz;*
|ZV     1
p/I|E
t_qS
v#}n
[([Hx!
X|}2
2Hk0
9nDQ
Ne-wN
M)g9
#(^g]m
aI7c72|
G'SZ
%gSES
'/P3:
bD8sp
@X6m
^BPv
ab={
8R&L
.xo}
(,l#
hdqo
`O>X4
yR9Y/
c}.s
B=e"
W:;Jo
|5Z*
f(ac
4nAM
+3d .|
s+^tf
E/4|
xS2&
p}qEMK
teqi|X;^
4T%KZ
4%?5
H)yy
>]8i
ik<T
>Tc'
1{_e41
6?>!gU
L'S<,
CUnb
qdyd
~_Gb
3x3U
TyAB
6xHq
SFJW
Yq!6
<LJq
5nO$$vp![.
S.K3
`{2 
|c%z
{xl+N
        'RSd
]?a"
X_7^
:'RO
Fy=W
`.KdIX
========== B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
LjFCj
X|&O
yS@1Q
v}|S
A8Z#f
ctx#H
8{=9
g^U2
O]'/
P\Y~
81xH
fw~z
D:Fiwa
_&LC
"0Pf
,9{$
CnX|
DHxq!\
9"=>-"
J='h
T1h,wxu
f5s<
O+b)
f}L|
,KaI
J!iu
cqd{03KL
m(g)w
L       *8
o;`;|
}j7H
{ 1c
%5kY
u'4`n
Q_g'
J?L<n
h(,AzF
zX#dG:Q
(jG|P@
qo]Leb
Da}K
t/Pjw
|37n
RiS{
CmMA
iNs!@
M1eR
```

Hiểu được strings: trích chuỗi ký tự có thể đọc từ 1 file cho trước

## BANDIT LEVEL 10

Kết nối máy chủ

```text
┌──(kali㉿kali)-[~]
└─$ ssh -p 2220 bandit10@bandit.labs.overthewire.org
```

Liệt kê danh sách các file

```text
bandit10@bandit:~$ ls -la
total 24
drwxr-xr-x   2 root     root     4096 Oct 25 13:37 .
drwxr-xr-x 150 root     root     4096 Oct 25 13:40 ..
-rw-r--r--   1 root     root      220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root     root     3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root     root      807 Feb 13  2026 .profile
-rw-r-----   1 bandit11 bandit10   69 Oct 25 13:37 data.txt
```

Gợi ý từ đề: password được mã hóa base64  
lệnh base64 -d: giải mã về dạng văn bản gốc

```text
bandit10@bandit:~$ base64 -d data.txt
The password is pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
```

Hiểu được cách mã hóa, giải mã bằng base64 có trong Linux

## Tổng kết

Như vậy, sau 10 level bandit, có thể sử dụng được một số lệnh cơ bản như:

- `ssh`: truy cập máy chủ từ xa
- `ls`: liệt kê danh sách file
- `cat`: đọc nội dung file
- `cd`: truy cập vào directory
- `cat ./`: đọc file chứa ký tự đặc biệt "." ở đầu file
- `backslash (\) hoặc ngoặc kép ("")`: dùng khi tên file có chứa spaces
- `file`: xác định loại file thực sự là gì
- `find -type f -size -executable`: tìm kiếm file khi biết thuộc tính cho trước
- `find -type f -user -goup`: tìm kiếm file khi biết user, group sở hữu
- `du`: xác định tổng dung lượng của file, thư mục
- `grep`: tìm kiếm dòng theo key cho trước
- `sort`: sắp xếp lại các dòng trong file
- `sort <ten_file> | uniq -u`: sắp xếp lại các dòng trong file, loại bỏ các dòng trùng liền nhau, giữ lại dòng chỉ xuất hiện 1 lần
- `strings`: trích chuỗi ký tự có thể đọc được từ trong file
- `base64, base64 -d`: mã hóa, giải mã dữ liệu có trong file
