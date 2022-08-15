Ecole42-42SEOUL 
==================
    Cadet : May 3rd, 2021~    

# Index
1. [Libft : C 라이브러리 및 링크드리스트 구현 ](#libft--c-라이브러리-및-링크드리스트-구현)
2. [File processing : Get Next Line ](#file-processing--get-next-line)
3. [Network ](#network)  
4. [Printf : Mimic the real printf ](#printf--mimic-the-real-printf)
5. [Java ](#Java)
6. [Push Swap ](#Push Swap)
______________________________________________________________

<br>  
<br>  
<br>  

## Libft : C 라이브러리 및 링크드리스트 구현  
  * [배운내용들 ](#배운내용들)
  * [Part1 : C Library Function ](#part1--c-library-function)
  * [Part2 : Additional Function ](#part2--additional-function)
  * [Part3 : Linked List ](#part3--linked-list)

### 배운내용들   
+ 지역변수의 주소를 리턴시 주의 (동적할당)   
-> 함수 호출할때 동적할당 할 포인터를 넘겨줘야 함
+ **Be Careful!:** --n vs n--
+ Short Circuit Evaluation in while condition
+ Makefile
  + ar : create and maintain library archives  
    [option]    
    + c : Create the archive. The specified archive is always created if it did not exist, when you request an update. But a warning is issued unless you specify in advance that you expect to create it, by using this modifier.
    + r : Insert the files member... into archive (with replacement). This operation differs from q in that any previously existing members are deleted if their names match those being added.
    + s : Write an object-file index into the archive, or update an existing one, even if no other change is made to the archive. You may use this modifier flag either with any operation, or alone. Running "ar s" on an archive is equivalent to running ranlib on it.
  
### Part1 : C Library Function
+ memset (ft.memset.c) - fill a byte string with a byte value   
+ bzero (ft_bzero.c)   
+ memcpy (ft_memcpy.c)   
+ memccpy (ft_memccpy.c) - copy string until character found(max n byte, c included), return NULL if c unfound.   
+ memmove (ft_memmove.c) - copies len bytes from string src to string dst.  The two strings **may overlap**    
+ if,  dst==NULL && src == NULL, return NULL   
+ check (src < dst) vs (dst < src)      
+ memchr (ft_memchr.c)
+ int memcmp(const void *s1, const void *s2, size_t n) - (ft_memcmp.c) : compares byte string s1 against byte string s2.  Both strings are assumed to be n bytes long
+ s1과 s2의 변수에 모두 0 이 나오더라도 상관없이 서로 다른 값이 나오거나 길이 n까지 계속 비교
+ strlen (ft_strlen.c)
+ isalpha (ft_isalpha.c)
+ isdigit (ft_isdigit.c)
+ isalnum (ft_isalnum.c)
+ isascii (ft_isascii.c)
+ isprint (ft_isprint.c)
+ toupper (ft_toupper.c) : **Be careful**  'a' > 'A' 
+ tolower (ft_tolower.c)
+ strchr (ft_strchr.c) : locates the first occurrence of c (converted to a char) in the string pointed to by s.   **The terminating null character is considered to be part of the string; therefore if c is \`\0', the functions locate the terminating \`\0'.**
+ strrchr (ft_strrchr.c)
+ strncmp (ft_strncmp.c)
+ strlcpy (ft_strlcpy.c) : Be careful about return value (length of str tried to copy), NULL-terminating the result = copy dstsize - 1 (except dstsize == 0)
+ strlcat (ft_strlcat.c) : Be careful about return value = strlen(src) + min(dstsize, strlen(dst))
+ strnstr (ft_strnstr.c) : **Short Circuit Evaluation in While Condition**
+ atoi (ft_atoi.c) : whitespace=' ' , '\n', '\t', '\v', '\f', '\r'
+ calloc (ft_calloc.c)
+ strdup (ft_strdup.c)   
       
### Part2 : Additional Function
| **Function name**         | ft_substr                                                         | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | char *ft_substr(char const *s, unsigned int start,size_t len)    | 
| **Parameters**           | #1.  The string from which to create the substring. 
||#2.  The start index of the substring in the string ’s’.   
||#3.  The maximum length of the substring.||
| **Return value**          | The substring.  NULL if the allocation fails.                     | 
| **Description**           | Allocates (with malloc(3)) and returns a substring from the string ’s’.   The substring begins at index ’start’ and is of maximum size ’len’. | 

| **Function name**         | ft_strjoin                                                         | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | char *ft_strjoin(char const *s1, char const *s2)   | 
| **Parameters**           | #1.  The prefix string.
||#2.  The suffix string.       
| **Return value**          | The new string.  NULL if the allocation fails.                    | 
| **Description**           | Allocates (with malloc(3)) and returns a new string, which is the result of the concatenation of ’s1’ and ’s2’. |     

| **Function name**         | ft_strtrim                                                         | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | char *ft_strtrim(char const *s1, char const *set)   | 
| **Parameters**           | #1.  The string to be trimmed
||#2.  The reference set of characters to trim.      
| **Return value**          | The trimmed string.  NULL if the allocation fails.                    | 
| **Description**           | Allocates (with malloc(3)) and returns a copy of ’s1’ with the characters specified in ’set’ removed from the beginning and the end of the string.|     

| **Function name**         | ft_split                                                         | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | char **ft_split(char const *s, char c)   | 
| **Parameters**           | #1.  The string to be split.
||#2.  The delimiter character.     
| **Return value**          | The array of new strings resulting from the split. NULL if the allocation fails.                    | 
| **Description**           |Allocates (with malloc(3)) and returns an array of strings obtained by splitting ’s’ using the character ’c’ as a delimiter.  The array must be ended by a NULL pointer.|   

| **Function name**         | ft_itoa                                                         | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             |char *ft_itoa(int n)  | 
| **Parameters**           | #1.  the integer to convert.
| **Return value**          | The string representing the integer.  NULL if the allocation fails.|
| **Description**           |Allocates (with malloc(3)) and returns a string representing the integer received as an argument.Negative numbers must be handled.|

| **Function name**         | ft_strmapi                                                    | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | char *ft_strmapi(char const *s, char (*f)(unsigned int, char))   | 
| **Parameters**           | #1.  The string on which to iterate.
||#2.  The function to apply to each character.
| **Return value**          | The string created from the successive applications of ’f’.  ㄲeturns NULL if the allocation fails. | 
| **Description**           |Applies the function ’f’ to each character of the string ’s’ to create a new string (with malloc(3)) resulting from successive applications of ’f’.|   

| **Function name**         | ft_putchar_fd                                                    | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | void ft_putchar_fd(char c, int fd)   | 
| **Parameters**           | #1.  The character to output.
||#2.  The file descriptor on which to write.
| **Return value**          | None | 
| **Description**           | Outputs the character ’c’ to the given file descriptor.|

| **Function name**         | ft_putstr_fd                                                    | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | void ft_putstr_fd(char *s, int fd)   | 
| **Parameters**           | #1.  The string to output.
||#2.  The file descriptor on which to write.
| **Return value**          | None | 
| **Description**           | Outputs the string ’s’  to the given file descriptor.|

| **Function name**         | ft_putendl_fd                                                    | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | void ft_putendl_fd(char *s, int fd)   | 
| **Parameters**           | #1.  The string to output.
||#2.  The file descriptor on which to write.
| **Return value**          | None | 
| **Description**           | Outputs the string ’s’  to the given file descriptor, followed by a newline.|

| **Function name**         | ft_putnbr_fd                        | 
|:----------------------| :-------------------------------------- |  
| **Prototype**             | void ft_putnbr_fd(int n, int fd)   | 
| **Parameters**           | #1.  The integer to output.
||#2.  The file descriptor on which to write.
| **Return value**          | None | 
| **Description**           | Outputs the integer ’n’ to the given file descriptor.|

## Part3 : Linked List
```C
typedef struct		s_list
{
	void		*content;
	struct s_list	*next;
}			t_list;
```

| **Function name**         | ft_lstnew                                                    | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | t_list *ft_lstnew(void *content)   | 
| **Parameters**           | #1.  The content to create the new element with.|
| **Return value**          | The new element. | 
| **Description**           | Allocates (with malloc(3)) and returns a new element.  The variable ’content’ is initialized with the value of the parameter ’content’.  The variable ’next’ is initialized to NULL.|

| **Function name**         | ft_lstadd_front                                                    | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | void ft_lstadd_front(t_list **lst, t_list *new)   | 
| **Parameters**           | #1.  The address of a pointer to the first link of a list.|
||#2.  The address of a pointer to the element to be added to the list|
| **Return value**          | The new element. | 
| **Description**           | Adds the element ’new’ at the beginning of the list.|

| **Function name**         | ft_lstsize                                                | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | int ft_lstsize(t_list *lst)  | 
| **Parameters**           | #1.  The beginning of the list.|
| **Return value**          | Length of the list. | 
| **Description**           | Counts the number of elements in a list.|

| **Function name**         | ft_lstlast                                                | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | t_list *ft_lstlast(t_list *lst)  | 
| **Parameters**           | #1.  The beginning of the list.|
| **Return value**          | Last element of the list. | 
| **Description**           | Returns the last element of the list.|

| **Function name**         | ft_lstadd_back                                                | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | void ft_lstadd_back(t_list **lst, t_list *new) | 
| **Parameters**           | #1.  The address of a pointer to the first link of a list.|
||#2.  The address of a pointer to the element to be added to the list.|
| **Return value**          | None | 
| **Description**           | Adds the element ’new’ at the end of the list. |

| **Function name**         | ft_lstdelone                                                | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | void ft_lstdelone(t_list *lst, void (*del)(void *)) | 
| **Parameters**           | #1.  The element to free.|
||#2.  The address of the function used to delete the content.|
| **Return value**          | None | 
| **Description**           | Takes as a parameter an element and frees the memory of the element’s content using the function ’del’ given as a parameter and free the element. The memory of ’next’ must not be freed.|

| **Function name**         | ft_lstclear                                                | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | void ft_lstclear(t_list **lst, void (*del)(void *)) | 
| **Parameters**           | #1.  The adress of a pointer to an element.|
||#2.  The adress of the function used to delete the content of the element.|
| **Return value**          | None | 
| **Description**           | Deletes and frees the given element and every successor of that element, using the function ’del’ and free(3). Finally, the pointer to the list must be set to NULL.|

| **Function name**         | ft_lstiter                                                | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | void ft_lstiter(t_list *lst, void (*f)(void *)) | 
| **Parameters**           | #1.  The adress of a pointer to an element.|
||#2.  The adress of the function used to iterate on the list.|
| **Return value**          | None | 
| **Description**           | Iterates the list ’lst’ and applies the function ’f’ to the content of each element.|

| **Function name**         | ft_lstmap                                                | 
|:----------------------| :---------------------------------------------------------------- |  
| **Prototype**             | t_list *ft_lstmap(t_list *lst, void *(*f)(void *), void (*del)(void *)) | 
| **Parameters**           | #1.  The adress of a pointer to an element.|
||#2.  The adress of the function used to iterate on the list.|
||#3.  The adress of the function used to delete the content of an element if needed.|
| **Return value**          | The new list.  NULL if the allocation fails. | 
| **Description**           | Iterates the list ’lst’ and applies the function ’f’ to the content of each element.  Creates a newlist resulting of the successive applications of the function ’f’.  The ’del’ function is used to delete the content of an element if needed.|
   
<br>
<br>

## File processing : Get Next Line
### file descriptor
    file descriptor 의 값(fd) = 프로세스가 유지하고 있는 FD Table의 index   
- FD Table의 각 칸들은 FD Flag와 File Table Pointer를 가지고 있음
- File Table의 각 칸들은 mode와 inode Table Pointer의 Offset을 가지고 있음
- inode Table은 소유자 그룹, 접근 모드(읽기, 쓰기, 실행 권한), 파일 형태, 아이노드 숫자(inode number, i-number) 등 해당 파일에 관한 정보를 가지고 있음.


- 기본적으로 할당되는 파일 디스크립터   
0 : 표준 입력 (Standard Input)   
1 : 표준 출력 (Standard Output)   
2 : 표준 에러 (Standard Error)   
   
- OPEN_MAX (limits.h)   
(기본적으로 할당되는 파일 디스크립터를 포함) OS가 동시에 열 수 있는 최대 파일 개수를 알려주는 환경 변수 
   
      
<br>
<br>   

## Network    
* [IP address ](#ip-address)   
* [IP Class ](#ip-class)  
* [Default Gateway ](#default-gateway)    
* [Port ](#port)
* [Netmask ](#netmask)   
* [subnet mask ](#subnet-mask)   
* [Public IP, Private IP ](#public-ip-private-ip)   
* [고정 IP , 유동 IP ](#고정-ip--유동-ip)   
* [Protocol ](#protocol)   
* [Protocol Layering ](#protocol-layering) 
* [OSI 7 Layer (Open System Interconnection) ](#osi-7-layer-open-system-interconnection)
* [TCP , UDP](#tcp--udp)   
* [DHCP server , DHCP protocol ](#dhcp-server--dhcp-protocol)
* [DNS server , DNS protocol ](#dns-server--dns-protocol)
* [Routing ](#routing)
--------------------------------   
<br>

### IP address
호스트 ( 장치 - 컴퓨터,프린터,라우터 ..) 를 식별하는 32비트 숫자(IPv4)   
    
    네개의 영역이 점으로 분리된 십진수 형식(dot-decimal notice)   
    
    ex)192.168.123.132 = 11000000.10101000.01111011.100000100   
    각 8비트 섹션을 '옥텟'이라고 부른다.

   + 구조 = Network ID + Host ID   
        * Network ID : 인터넷 상에서 모든 Host들을 전부 관리하기 힘들기에 Network의 범위를 지정하여 관리하기 쉽게 만들어낸 것 ( ex. 우리집 아파트의 주소 )
        * Host ID : 각 호스트들을 관리 (ex. 우리집 호수)   

#### IPv6 
Translator가 있어야 IPv4 주소와 통신, IPv4주소에 대해서 IPv6 주소를 겹치넨 오버레이 방식을 통해서도 해결 가능   
1. IPv6 주소의 길이는 128 비트이다. (16 바이트) = 2^128 로 약 340 * Billion * Billion * Billion 개 만큼 주소를 사용할 수 있다는 의미이다.
2. IPv4 주소에서는 Octet을 . (Dot)으로 구분 했다면, IPv6 주소에서는 2개 Octet을 : (Colon)으로 구분한다.
3. 1 바이트는 2개의 16진수로 표현되며 (1 바이트 = 8 비트 = 2개의 16진수), 총 16 바이트 길이를 2 바이트 단위로 묶으면 8개의 그룹이 : (Colon)`으로 구분 되는 형식이므로 총 32개의 16진수로 표현된다. (한 그룹당 4개의 16진수로 표현되므로)
4. 간혹 주소 표현에 있어서 :: (Double Colon)으로 표기된 것을 볼 수 있는데, 이 의미는 0으로 채워진 2 바이트가 여러 그룹 있다는 것이다.
    ex. 2001:DB8:0:0:8:800:200C:417A = 2001:DB8::8:800:200C:417A   
  
<br>
   
### IP Class

네트워크 영역과 호스트 영역을 나누는 방법(약속)   
= 네트워크 크기에 따른 구분   
= 하나의 네트워크에서 몇개의 호스트 IP까지 가질 수 있는가

<img src="png/IP_Class.png"  width="500" height="250">

| **클래스** |  **IP구분주소(s:네트워크 주소, h:호스트주소)**      | 네트워크 범위(개수)      | 호스트 범위(개수)  |
|:---------| :-------------------------------------------| :-------------------| :-------------  | 
| A        | 0sss ssss. hhhh hhhh. hhhh hhhh. hhhh hhhh  | 1 ~ 126 시작         | 2^24 - 2        |
| B        | 10ss ssss .ssss ssss. hhhh hhhh. hhhh hhhh  | 128.0 ~ 191.255 시작 | 2^16 - 2        |
| C        | 110s ssss. ssss ssss. ssss ssss. hhhh hhhh  | 128.0 ~ 191.255 시작 | 2^8 - 2         |

+ 클래스 D,E(멀티 캐스트용, 연구용으로 사용) :  자주 사용하진 않음.
+ Broadcast address = 호스트 주소가 모두 1인 경우    
+ Network address = 호스트 주소가 모두 0인 경우
  
<br>
   
### Default Gateway   

- 내부 네트워크에서는 라우터 없이도 통신이 가능(같은 브로드캐스트 도메인에서는 라우터 없이 통신 가능)
- 통신 시 목적지를 찾기 위해 내부 네트워크에서 먼저 찾음
- 없을 경우 기본 게이트웨이를 통해 외부 네트워크에서 목적지를 찾음(라우터의 이더넷 인터페이스)
- 라우터에는 인터페이스 별로 각각 IP를 배정
- 스위치나 허브는 IP주소를 장비별로 하나씩만 배정
(관리를 위한 것이지 IP주소를 배정하지 않아도 통신에 지장이 없음, 단, IP 주소 배정시 충돌이 없어야 함)   

Gateway = 상호 연결된 네트워크에서 Packet-Switching을 이용하는 컴퓨터    
(같은 망 내에 있을 떄에는 Rounter, 다른 Domain의 경우 Gateway)   

- Router : 서로 다른 네트워크를 연결해주는 장치 (공유기)
  
<br>
   
### Port
운영 체제 통신의 종단점. 소프트웨어에서는 네트워크 서비스나 특정 프로세스를 식별하는 논리 단위이다.   
(IP address : 컴퓨터를 찾을 때, Port : 컴퓨터안에서 프로그램을 찾을 때)   

#### Well-Known Port
+ 0번    ~  1023번  : Well-known port, 잘 알려진 포트 (특정한 쓰임새를 위해서 할당한 TCP, UDP 포트 번호)
+ 1024번 ~ 49151번 : registered port, 등록된 포트
+ 49152번 ~ 65535번 : dynamic port, 동적 포트
   
|**PORT**|**Protocol**|**용도**                                         |
|:-------|:-----------|:-----------------------------------------------|
| 20     | FTP        | FTP - 데이터 전송 포트                             |
| 21     | FTP        | FTP - 제어 포트                                  |
| 22     | SSH        | Secure Shell - ssh, sftp 같은 프로토콜 및 포트 포워딩 |
| 23     | Telnet     | 텔넷 프로토콜 - 암호화 되지 않은 텍스트 통신             |
| 25     | SMTP       | Simple Mail Transfer Protocol - 이메일 전송 프로토콜|
| 53     | DNS        | Domain Name System                             |
| 80     | HTTP       | HyperText Transfer Protocol - 웹 페이지 전송 프로토콜|
| 123    | NTP        | Network Time Protocol - 시간 동기화 프로토콜         |
| 443    | HTTPS      | HyperText Transfer Protocol over Secure Socket  |
| 514    | Syslog     | 시스템 로그 전송 프로토콜                             |

<br>

### Netmask 
네트워크 주소 부분의 비트를 1로 치환한 것   

    IP 주소와 넷마스크르 AND 연산 하면 네트워크 주소를 얻을 수 있음  

    ex) 203.0.113.4 = 203.0.113(네트워크 주소) +4(호스트 주소)   
    넷마스크 : 255.255.255.0 (= 11111111.11111111.11111111.0)   
  
<br>
   

### subnet mask 
기본 서브넷 마스크 = 넷마스크   
메인이 아닌 어떤 가공을 통한 네트워크를 만들기 위해서 씌우는 마스크
   
 1. 높은 클래스의 IP 주소를 받아서 서브넷을 만들지 않고 그냥 사용하는 경우 브로드캐스트 도메인이 너무 커져서 브로드캐스트가 지나치게 많이 발생하여 통신이 불가능해 지게 되는데 이때 서브네팅을 통하여 IP 주소를 네트워크 상태에 맞게 쪼개서 사용하게 된다. 이렇게 나눠진 네트워크들은 당연히 다른 브로드캐스트 도메인을 사용하게 되기 때문에 라우터를 통해서만 통신이 가능하다. 이렇게 쪼개어진 네트워크들을 서브넷, 그리고 이 서브넷을 만들 때 사용하는 것이 서브넷 마스크다.    

 2. IP의 어디 까지가 네트워크 부분이고 어디 까지가 호스트 부분인지 알려주는 용도로도 사용 된다. 그렇기 때문에 네트워크를 잘게 나누지 않을 때에도 디폴트 서브넷 마스크라는 것이 존재해서 어떠한 경우에도 서브넷 마스크는 존재 하게 된다. A 클래스의 디폴트 서브넷 마스크는 255.0.0.0, B 클래스는 255.255.0.0, C 클래스는 255.255.255.0이다.

#### Subnetting <-> Supernetting
큰 네트워크를 작은 여러 개의 네트워크로 나누는 기법. 
CIDR 표기법 : /뒤에 네트워크 주소의 범위를 나타냄   
ex. 192.168.0.1/24 : 앞에서부터 24비트가 네트워크 주소
  
<br>
   
### Public IP, Private IP
+ Public IP (공용 IP 주소) : 인터넷 사용자의 로컬 네트워크를 식별하기 위해 ISP(인터넷 서비스 공급자)가 제공하는 IP 주소   
    * 전세계에서  유일한 IP주소를 가짐   
    * 공인 IP 주소가 외부에 공개되어 있기에 인터넷에 연결된 다른 PC로부터의 접근이 가능하다. 따라서 공인 IP 주소를 사용하는 경우에는 방화벽 등의 보안 프로그램을 설치할 필요가 있다.   

+ Private IP (사설 IP 주소): 일반 가정이나 회사 내 등에 할당된 네트워크의 IP 주소   
    IPv4의 주소부족으로 인해 서브넷팅된 IP이기 때문에 라우터에 의해 로컬 네트워크상의 PC 나 장치에 할당된다.   

    * 주소대역   
    Class A : 10.0.0.0 ~ 10.255.255.255   
    Class B : 172.16.0.0 ~ 172.31.255.255   
    Class C : 192.168.0.0 ~ 192.168.255.255
   
+ Public IP vs. Private IP  
<img src="png/IPs.png"  width="700" height="350">

|       | **Public IP(공인 IP))** | **Private IP(사설 IP)** |
|-------|------------------------|-------------------------|
|할당 주체|	ISP(인터넷 서비스 공급자)	| 라우터(공유기)              | 
|할당 대상|	개인 또는 회사의 서버(라우터) |	개인 또는 회사의 기기        |
|고유성   |	인터넷 상에서 유일한 주소	 | 하나의 네트워크 안에서 유일   |
|공개 여부|	내/외부 접근 가능          |	외부 접근 불가능         |
     
<br>
   
### 고정 IP , 유동 IP
   
고정 IP : 한번 부여되면 IP를 반납하기 전까지는 다른 장비에 부여할 수 없음   
유동 IP : 장비에 고정적으로 부여하는게 아닌, 사용할 때 남아있는 IP중에서 돌아가면서 부여     

    ex) 인터넷 상에서 서버 운영 - Public IP, 고정 IP   
    집에서 사용하는 인터넷 서비스 업체 - Public IP, 유동 IP   
    공유기 내부 - Private IP, 유동 IP   
    
<br>
   
### Protocol    
Sender 와 Receiver 상호간에 통신을 효율적으로 혹은 특정 목적을 달성하기 위한 규약    
+ Format : 통신에 있어서 메시지의 형식   
+ Order : 메시지를 어떤 순서로 받을 것인지   
+ Action : 해당 메시지를 받거나 전달했을 때 수행할 행동   
   
=> 위의 3가지 요건을 지켜야 함.  
     
<br>
   
### Protocol Layering    
프로토콜은 layer라는 단계(기능별로 계층을 나누어 놓은 것)로 구성된다.   

+ Protocol Stack = 층층이 둔다는 점에서 layering과 의미 동일   
특정 Protocol로 사용자와 통신을 하는 과정에서 메세지의 Delivery가 발생했다고 하면, 그외의 일은 한 장치에서 모두 수행하지 않는다.    
즉, Protocol이 수행하는 특정 행위 외의 모든 것들을 하위 계층의 Protocol에게 맡긴다. (하위 계층의 Protocol은 다시 하위 계층의 Protocol에게 위임) = Recursive Relationship   
이 때의 논리 구조를 Protocol Stack 이라 부른다.   
    
<br>

+ 기대 효과
	+ 각 protcol은 상호독립적인 기능을 가진다 -> 독립적인 수정이 가능   (<-> 하위 layer서비스에 의존)
	+ 각 protocol의 내부를 일종의 블랙박스라고 여길 수 있다 -> 내부 동작 원리에 대해서 전혀 지식이 없더라도 Input을 넣었을 때 Output을 볼 수 있다.   
<br>
   
+ Protocol Layering의 원칙   
    1. Bidirectional (양방향성) 

        통신을 해야하는 경우에 각 Layer는 송신과 수신 두 가지에 대해서 수행할 수 있어야 한다. (Sender, Receiver를 수행할 수 있어야 한다는 것)

    2. 두 객체 아래의 Layer들은 동일하게 쌓여 있어야 한다.   
      
<br>
   
### OSI 7 Layer (Open System Interconnection)   
4개의 layer로 보기도 함   
= 1,2 계층을 묶어서 Link Layer, 5~7계층을 묶어서 Application Layer, 나머지 3,4계층   

| **계층** |  **이름**     | |
|:-----------------| :------------| :------------| 
| 7       | Application  | 네트워크 자원에 접근할 수 있도록 해주는 Layer (송신과 수신을 위한 데이터를 네트워크에 제공), 사용자에게 보이는 부분|
| 6       | Presentation | 데이터에 대한 Translate, Encrypt (Decrypt), Compress (Decompress)을 수행, 데이터를 Network Format <-> Application Format|
| 5       | Session      | Session 대한 생성, 관리, 종료를 담당 |
| 4       | Transport    | 메세지를 구성하여 넘겨주어(unreliable data delivery) error detection / corrrection 수행 |
| 3       | Network      | Packet의 형태로 Source에서 Destination으로 운송(Routing), 목적지에 대한 Data Link Layer의 주소를 명시할 수 있어야 데이터를 성공적으로 보낼 수 있음. |
| 2       | Datalink     | 비트 데이터 혹은 Packet을 기기 간 Hop-to-Hop 전달                               |
| 1       | Physical     | 전기신호를 통해 물리적 통신 (Data Link Layer로부터 받은 Frame을 실제 비트로 해석할 수 있도록 비트 스트림으로 만듬)|

+ Packet : Pack + Bucket = 우체국에서 큰 화물을 적당한 크기로 나누어서 운송장을 붙이듯이 네트워크를 통해 전송되는 데이터 조각   

+ Hip-to-Hop 전달 : 서로 속한 네트워크가 같으면서 인접한 기기 (Adjacent Node)에게 데이터를 전달한다(기기가 가진 실제 주소 - MAC 주소 - 를 이용), Errorr 전달됨   

+ Mac 주소 : (= Media Access Control) 각 기기의 네트워크 카드(하드웨어)에 부여된 고유한 물리적 주소   

+ Routing : Source 에서 Destination 까지 데이터를 보내기 위해 가장 좋은 경로를 결정하는 기능   

+ Internetworking (네트워크 간의 상호 작용) : interface 간의 송수신 = 최종 Destination까지의 통신 + 중간 개체들까지의 송수신   
(endpoint간의 packet 송수신, 다른 네트워크의 Gateway 혹은 Router간의 Packet 송수신도 포함)   

+ Network Layer 에서 사용하는 주소 : IP 주소 -> 기기에 대한 실질적인 주소가 아닌 logical address.   

+ Connection-Oriented Protocol 의 기능
    - Connection Management (TCP의 경우 3 Hand-Shaking)
    - Connection Multiplexing (Port를 이용한)
    - Segmentation (SCTP의 Chuck)
    - Reliable Delivery 
    - Flow Control(수신 측에서 수행), Congestion Control (송신 측에서 수행)   

+ Session : 인간이 일하는 단위 (Connection을 담고 있기 때문에, 전반적인 Connection을 관리힘)   
Endpoint를 사용하는 사용자 간의 Application Process들 사이에 Session을 열고 닫고 관리하는 메커니즘을 수행한다. 따라서 두 Host 사이에 첫 Connection을 열기도 하고, 이렇게 열린 Session을 통해서 정해진 시간동안 데이터 송신과 수신을 가능하게 해준다.   
    
    예를 들면, VoIP(Voice over IP)에서 사용되는 SIP (Session Initiate Protocol)가 이에 해당한다.
   
   이러한 Session Layer가 중요한 이유는, Endpoint간 메세지 송신 수신을 진행하면서 Dialog Control (Endpoint의 Token을 이용하여 누가 전송할 차례인지에 대한 순서 조정 및 관리)과 Synchronization (Stream으로 들어오는 데이터에 대해서 동기화 지점을 기록)이 가능하도록 만들어주기 때문이다.   

+ Session layer 종류   

<img src="png/session_layer.png">   

<br>
<br>

+ OSI 7 Layer 이용의 장점
    1. 한 계층에서의 수정이 다른 계층에 대한 수정을 야기하는 것을 방지할 수 있다.
    2. 산업적으로 표준화를 이끌어 낼 수 있다.
    3. 네트워크 통신 과정을 여러 작은 요소로 쪼갬으로써 개발, 디자인, 문제 해결 등을 용이하게 한다.
    4. 네트워크 구성 요소의 표준화를 통해  네트워크에 대한 여러 공급 업체를 개발할 수 있다.
    5. 네트워크 관리자에게 네트워크 관리를 용이하게 할 수 있다. (문제가 생겼을 때 전체를 탐색하는 것이 아니라 해당 `Layer`만 찾아보는 식으로 빠르고 효율적으로 대처를 할 수 있다.)
  
<br>
   
### TCP , UDP
네트워크 통신시 사용되는 프로토콜   

- TCP : (전화로 통화하기) **Connection-Oriented Service** , 데이터에 대한 무결성이 보장됨 (**3-way Handshaking**), 양방향 데이터 전송 가능, Stream Data Service 제공 -> 상위 계층으로부터 수신한 데이터 스트림을 segment 형식의 단위로 분리하여 네트워크로 전송하며 목적지에서 TCP에 의해 segment를 재조립, reliability service(segment에 포함된 checksum을 이용하여 손상여부를 검사함) , flow control(sliding window)->상호협의한 윈도우 크기만큼 데이터를 송신(송신한 데이터에 대한 응답이 아직 안왔어도), Congestion Control (과도한 패킷이 들어와 라우터의 버퍼 용량을 초과하게 될 때 혼잡이 발생하고 패킷들이 손실되는 것을 방지)

- UDP : (확성기로 소리치기) **Connectionless Service**(송신측,수신측간에 접속 절차를 거치지 않음), 3-way Handshaking/ 데이터 스트림 서비스 / 재전송 서비스 / 혼잡 제어 기능 수행 x, Best Effort Service (신뢰성은 보장하지 않음), 신뢰성 보장 서비스로 인한 데이터 전송 지연이 발생하지 않아 신속한 데이터 전송 가능(실시간으로 트래픽을 전송하는 멀티미디어 서비스, 단순한 데이터 요청 및 응답, 오류제어가 불필요한 경우나 내부적으로 매커니즘을 갖고 있는 경우, 멀티캐스트와 브로드케스트 서비스에 사용)
  
<br>
   
### DHCP server , DHCP protocol   

DHCP = Dynamic Host Configuration Protocol   
호스트의 IP주소와 각종 TCP/IP 프로토콜의 기본 설정을 클라이언트에게 자동적으로 제공해주는 프로토콜   
네트워크에 사용되는 IP주소를 DHCP서버가 중앙집중식으로 관리

+ DHCP의 구성 = DHCP 서버 + DHCP 클라이언트   
DHCP를 통한 IP 주소 할당은 “임대”라는 개념을 가지고 있는데 이는 DHCP 서버가 IP 주소를 영구적으로 단말에 할당하는 것이 아니고 임대기간(IP Lease Time)을 명시하여 그 기간 동안만 단말이 IP 주소를 사용하도록 하는 것
  
<br>
   
### DNS server , DNS protocol
DNS = Domain Name System   
    도메인 네임을 IP 주소로 Mapping   
    DNS 메시지를 전달하기 위해 하위 트랜스포트 계층의 프로토콜을 이용하므로 어플리케이션 계층 프로토콜이다  

동작 예시 - naver.com을 찾는다고 가정
1. DNS Client(웹 브라우저등) 로컬 DNS에게 www.naver.com을 질의한다
2. 로컬 DNS가 Root DNS에게 www.naver.com을 묻는다
3. Root DNS가 com을 인식하고 com을 관리하는 최상위 도메인 DNS 서버의 IP를 로컬 DNS에게 알려준다
4. 다시 로컬 DNS가 com도메인을 관리하는 최상위 도메인 DNS서버에게 www.naver.com을 질의한다
5. 최상위 도메인 DNS서버가 naver.com을 인식하고 naver.com을 관리하는 책임DNS 서버의 IP를 로컬 DNS에게 알려준다
6. 로컬 DNS는 책임 DNS서버에게 www.naver.com을 질의하고 
7. 책임 DNS서버에서 www.naver.com 호스트에 대한 IP를 알려준다
8. 로컬 DNS가 DNS Client에게 www.naver.com의 IP를 알려준다
  
<br>
   
### Routing   
데이터가 전달하는 과정에서 여러 네트워크들을 통과해야하는 경우 가장 빠른 길을 찾아주는 기능   

- Routing table : 목적지까지 갈 수 있는 모든 가능성있는 경로들을 따로 모아둔 테이블
- Static Routing, Dynamic Routing

|     | **Static Routing** | **Dynamic Routing** |
|-----|--------------------|---------------------|
| 개념 | 네트워크 관리자가 패킷의 경로를 임의로 결정하여 수동으로 구성, 항상 같은 경로로만 패킷 라우팅 경로를 설정, 유지 | 인접한 라우터들 사이에서 라우팅 프로토콜을 이용하여 네트워크 정보를 상호 교환하며 라우팅 테이블을 상시 자동적으로 생성하고 유지하는 라우팅 방식 | 
   
<br>
   
### Ping
네트워크 상태를 체크할 때 쓰이는 ICMP중 하나   
+ ICMP : TCP/IP에서 IP 패킷을 처리할 때 발생되는 문제를 알려주는 프로토콜.   
ICMP는 해당 호스트가 없거나, 해당 포트에 대기중에 서버 프로그램이 없는 등의 에러 상황이 발생할 경우 IP헤더에 기록되어 있는 출발지 호스트로 이러한 에러에 대한 상황을 보내주는 역할을 수행함

<br>
<br>

## Printf : Mimic the real printf
   
* [C Variadic Macros ](#c-variadic-macros)
   
--------------------------------
   
<br>
<br>

### C Variadic Macros ( 가변인자 매크로 )   
   
    header : stdarg.h   

* va_list   : 가변 인자 목록
* va_start  : 가변 인자를 가져올 수 있도록 가변 인자 시작 주소 참조하는 포인터 설정
* va_arg    : 가변 인자를 참조하는 포인터를 통해 역참조 후, 해당 데이터의 크기만큼 밀어 다음 인자를 참조
* va_end    : 가변 인자를 모두 처리 후, 가변인자를 가리키는 포인터를 NULL로 초기화
* va_copy   : 가변 인자 목록을 복사
   
<br>

(ex) 
```C
#include <stdarg.h>

int printf(const char *fmt, ...)
{
	char printf_buf[1024];
	va_list args; // 가변인자 목록  (포인터 선언)
	int printed;

	va_start(args, fmt); 
    // 가변인자 시작 주소를 참조하는 포인터의 위치 설정
    // (포인터는 fmt의 시작주소를 가리킴)
	
    printed = vsprintf(printf_buf, fmt, args);
    .
    .
    printf("%s", va_arg(args, char*));
    // 가변 인자를 char* 크기만큼 가져오기(역참조)
    .
    .
	va_end(args); // 포인터 NULL로 초기화

	puts(printf_buf);

	return printed;
}

```
  
### Buffer Management
printf가 버퍼에 저장 후 출력을 한다. 
따라서 write 와 printf 를 혼용할 경우 printf 를 먼저 호출했더라도 write 가 먼저 출력될 수 있다.

[ex]

```C
#include <stdio.h>
#include <unistd.h>

int main(){
  write(1, "1 ", 2);
  printf("2 ");
  write(1, "3 ", 2);
  printf("4 ");
}
```
> 
> 1 3 2 4

<br>
<br>

## Java
1. [서론 (전반적인 내용)](https://velog.io/@hsw08/javapreview)
2. [기본 문법](https://velog.io/@hsw08/Java-basic-grammar)
3. [예외 처리](https://velog.io/@hsw08/Java-exception-handling)
4. [객체 지향 문법](https://velog.io/@hsw08/Java-oop)
5. [interface](https://www.notion.so/hansw/interface-9bad144b2fff44c798755d4152e64736)

<br>
<br>

## Push Swap
<h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">1. Subject 설명</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p>설명</p><p><a href="https://medium.com/@jamierobertdawson/push-swap-the-least-amount-of-moves-with-two-stacks-d1e76a71789a">Push_Swap: The least amount of moves with two stacks</a></p></li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">1-1. Mandatory part :<span class="Apple-converted-space"> </span><code>push_swap</code></h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p>초기 상태</p><ul><li>스택 a, b로 이루어짐</li><li>스택 a 는 양수 또는 음수가 중복없이 들어있음</li><li>스택 b는 비어있음</li></ul></li><li><p>목표</p><ul><li>최소한의 개수의 명령어를 사용해 스택 a 에 주어진 수들을 오름차순 순으로 정렬 하는 것</li><li>사용 가능한 명령들<ul><li>sa : swap a - swap the first 2 elements at the top of stack a. Do nothing if there is only one or no elements).</li><li>sb : swap b - swap the first 2 elements at the top of stack b. Do nothing if there is only one or no elements).</li><li>ss : sa and sb at the same time. pa : push a - take the first element at the top of b and put it at the top of a. Do nothing if b is empty.</li><li>pb : push b - take the first element at the top of a and put it at the top of b. Do nothing if a is empty.</li><li>ra : rotate a - shift up all elements of stack a by 1. The first element becomes the last one.</li><li>rb : rotate b - shift up all elements of stack b by 1. The first element becomes the last one.</li><li>rr : ra and rb at the same time.</li><li>rra : reverse rotate a - shift down all elements of stack a by 1. The last element becomes the first one.</li><li>rrb : reverse rotate b - shift down all elements of stack b by 1. The last element becomes the first one.</li><li>rrr : rra and rrb at the same time.</li></ul></li></ul></li><li><p>입출력 예시</p><p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a31b5b51-79ff-450f-b6ad-ef5c5f83513f/Screen_Shot_2022-01-06_at_7.00.51_PM.png" alt="Screen Shot 2022-01-06 at 7.00.51 PM.png"></p></li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">1-2. Bonus part :<span class="Apple-converted-space"> </span><code>checker</code></h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>push_swap 프로그램 수행 후에, 스택 a의 숫자들이 정렬되어 있고 b는 비어 있는지 확인 → “OK” 출력</li><li>그 외에 “KO” 출력</li><li>standard error(주어진 숫자가 정수가 아닌 경우, 정수범위를 넘어가는 경우, 정수에 중복이 있는 경우, 출력된 명령어의 형식이 잘못된 경우) → “ERROR” 출력</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d8d69552-dae2-459a-88e6-7a72597940a4/Screen_Shot_2022-01-06_at_7.06.05_PM.png" alt="Screen Shot 2022-01-06 at 7.06.05 PM.png"></p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">2. 알고리즘 설명(push_swap)</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p>아이디어 : 하노이탑?</p><p><img src="https://images.velog.io/images/hsw08/post/79ad6f2b-d261-47ac-9176-93e49ca69ece/image.gif" alt="https://images.velog.io/images/hsw08/post/79ad6f2b-d261-47ac-9176-93e49ca69ece/image.gif"></p><blockquote><p>하노이 탑 게임은 아래와 같은 규칙에 따라야한다.</p></blockquote><ol><li>처음에는 모든 원반은 A기둥에 꽂혀있다.</li><li>모든 원반의 크기는 다르다.</li><li>원반은 세개의 기둥중 하나에 반드시 꽂혀야한다.</li><li>큰원반 밑에 작은원반이 있을 수 없다. 큰 원반이 아래에 있어야함.</li><li>한번에 가장 위에있는 원반 하나만을 옮길 수 있다.</li></ol></li></ul><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">🥕 전처리 : 크기순으로 인덱싱, 마킹</h2><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p>크기 순으로 인덱싱 ex) 2 1 3 6 5 8</p>

숫자 | 인덱스
-- | --
2 | 1
1 | 0
3 | 2
6 | 4
5 | 3
8 | 5

</li></ul></li></ol><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">🥕  스택 A → 스택 B</h2><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-python">WHILE stack A has elements with "false" value in "Keep in Stack A" field
      IF sa (swap a) is needed
            perform sa (swap a) command
            update markup
      ELSE IF head element of stack A has "false" value in "Keep in Stack A" field
            perform pb (push b) command
      ELSE
            perform ra (rotate a) command
</code></pre><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p>IF sa (swap a) is needed :</p><p>You have to perform <code>sa (swap a)</code> and then remake markup. We only have to update markup with chosen at previous steps parameters (as <code>markup_head</code>).</p><p>Then we have to compare how many elements will be kept in stack A with performed <code>sa (swap a)</code> and without it.</p><p>If after performing <code>sa (swap a)</code> more elements will be kept, it means that there is a reason to do it.</p><p>After all we have to unmake <code>sa (swap a)</code> and return result of our calculations.</p></li><li><p>swap a 가 필요한가: sa를 수행하여 기존의 markup에 갱신한다. 항상 갱신하는 것은 아니고 sa를 수행했을 때 (수행하지 않았을 때 보다) 스택에 들어있는 요소의 개수가 더 많은 경우에만 해당한다. 그렇지 않은 경우 기존의 markup으로 되돌린다.</p></li></ul><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">🥕  스택 B → 스택 A</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">pseudocode</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-python">WHILE stack B is not empty
      choose element in stack B for moving to stack A
      move stack A and stack B to prepare them for pa (push a) with chosen element
      perform pa (push a) command
</code></pre><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p>How to choose element in stack B for moving to stack A?</p><p>We have to calculate how many commands we need to perform for moving element from stack B to the top of its stack and how many commands we need to perform for moving suitable element from stack A to the top of its stack.</p><p>We have to calculate this value for each element in stack B and then choose element with the smallest calculated value and move it to stack A.</p></li><li><p>스택 A로 옮길 요소를 어떻게 결정하는가: 스택 B에 있는 각 요소에 대해서 스택 A로 옮기는데에 필요한 명령어의 개수를 계산한다</p></li></ul><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">🥕  스택 A 정렬</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">가장 작은 요소가 스택의 가장 위에 올때까지 움직인다(회전) → ra / rra</p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">🥕  코드 설명</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p>메인함수(push_swap.c)</p><pre><code class="language-c">int		main(int argc,
			char **argv)
{
	t_stack				*stack_index;
	t_stack				*stack_gt;
	t_command_list		*commands_index;
	t_command_list		*commands_gt;

	if (argc &gt;= 2)
	{
		check_dups((stack_index = parse(argc, argv)));
		
		index_stack(stack_index);
		opt_markup_stack(stack_index, &amp;markup_stack_index);
		commands_index = **solve**(stack_index, &amp;markup_stack_index);
		free_stack(stack_index);
		
		index_stack(stack_gt = parse(argc, argv));
		opt_markup_stack(stack_gt, &amp;markup_stack_gt);
		commands_gt = **solve**(stack_gt, &amp;markup_stack_gt);
		free_stack(stack_gt);
		
		print_commands((commands_index-&gt;size &lt; commands_gt-&gt;size) ?
			commands_index : commands_gt);
		free_command_list(commands_index);
		free_command_list(commands_gt);
	}
	else
		ft_putendl(ERR_PS_USAGE);
	return (0);
}
</code></pre></li><li><p>알고리즘 수행 파트(solve.c)</p><pre><code class="language-c">t_command_list	*solve(t_stack *a_stack,
									size_t (*markup_stack)(t_stack *, t_stack_elem *))
{
	t_command_list	*command_list;
	t_stack			*b_stack;

	command_list = init_command_list();
	b_stack = init_stack();
	solve_a(a_stack, b_stack, markup_stack, command_list); //A -&gt; B
	solve_b(a_stack, b_stack, command_list); // B-&gt;A
	align_a(a_stack, command_list); // A정렬
	free_stack(b_stack);
	return (command_list);
}
</code></pre></li></ul><hr style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p>참고자료</p><p><a href="https://github.com/VBrazhnik/Push_swap/wiki/Algorithm#how-to-choose-element-in-stack-b-for-moving-to-stack-a"></a><a href="https://github.com/VBrazhnik/Push_swap/wiki/Algorithm#how-to-choose-element-in-stack-b-for-moving-to-stack-a">https://github.com/VBrazhnik/Push_swap/wiki/Algorithm#how-to-choose-element-in-stack-b-for-moving-to-stack-a</a></p></li></ul>## 1. Subject 설명

- 설명
    
    [[Push_Swap: The least amount of moves with two stacks](https://medium.com/@jamierobertdawson/push-swap-the-least-amount-of-moves-with-two-stacks-d1e76a71789a)](https://medium.com/@jamierobertdawson/push-swap-the-least-amount-of-moves-with-two-stacks-d1e76a71789a)
    

### 1-1. Mandatory part : `push_swap`

- 초기 상태
    - 스택 a, b로 이루어짐
    - 스택 a 는 양수 또는 음수가 중복없이 들어있음
    - 스택 b는 비어있음
- 목표
    - 최소한의 개수의 명령어를 사용해 스택 a 에 주어진 수들을 오름차순 순으로 정렬 하는 것
    - 사용 가능한 명령들
        - sa : swap a - swap the first 2 elements at the top of stack a. Do nothing if there is only one or no elements).
        - sb : swap b - swap the first 2 elements at the top of stack b. Do nothing if there is only one or no elements).
        - ss : sa and sb at the same time.
        pa : push a - take the first element at the top of b and put it at the top of a. Do nothing if b is empty.
        - pb : push b - take the first element at the top of a and put it at the top of b. Do nothing if a is empty.
        - ra : rotate a - shift up all elements of stack a by 1. The first element becomes the last one.
        - rb : rotate b - shift up all elements of stack b by 1. The first element becomes the last one.
        - rr : ra and rb at the same time.
        - rra : reverse rotate a - shift down all elements of stack a by 1. The last element becomes the first one.
        - rrb : reverse rotate b - shift down all elements of stack b by 1. The last element becomes the first one.
        - rrr : rra and rrb at the same time.
- 입출력 예시
    
    ![Screen Shot 2022-01-06 at 7.00.51 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a31b5b51-79ff-450f-b6ad-ef5c5f83513f/Screen_Shot_2022-01-06_at_7.00.51_PM.png)
    

### 1-2. Bonus part : `checker`

- push_swap 프로그램 수행 후에, 스택 a의 숫자들이 정렬되어 있고 b는 비어 있는지 확인 → “OK” 출력
- 그 외에 “KO” 출력
- standard error(주어진 숫자가 정수가 아닌 경우, 정수범위를 넘어가는 경우, 정수에 중복이 있는 경우, 출력된 명령어의 형식이 잘못된 경우) → “ERROR” 출력

![Screen Shot 2022-01-06 at 7.06.05 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d8d69552-dae2-459a-88e6-7a72597940a4/Screen_Shot_2022-01-06_at_7.06.05_PM.png)

## 2. 알고리즘 설명(push_swap)

- 아이디어 : 하노이탑?
    
    ![https://images.velog.io/images/hsw08/post/79ad6f2b-d261-47ac-9176-93e49ca69ece/image.gif](https://images.velog.io/images/hsw08/post/79ad6f2b-d261-47ac-9176-93e49ca69ece/image.gif)
    
    > 하노이 탑 게임은 아래와 같은 규칙에 따라야한다.
    > 
    1. 처음에는 모든 원반은 A기둥에 꽂혀있다.
    2. 모든 원반의 크기는 다르다.
    3. 원반은 세개의 기둥중 하나에 반드시 꽂혀야한다.
    4. 큰원반 밑에 작은원반이 있을 수 없다. 큰 원반이 아래에 있어야함.
    5. 한번에 가장 위에있는 원반 하나만을 옮길 수 있다.

## 🥕 전처리 : 크기순으로 인덱싱, 마킹

1. 크기 순으로 인덱싱 
ex) 2 1 3 6 5 8
    
    
    | 숫자 | 인덱스 |
    | --- | --- |
    | 2 | 1 |
    | 1 | 0 |
    | 3 | 2 |
    | 6 | 4 |
    | 5 | 3 |
    | 8 | 5 |
2. Markup : 두 가지 방식 적용 후 더 좋은 결과 출력
    
    `print_commands((commands_index->size < commands_gt->size) ? 
                    commands_index : commands_gt);`
    
    (스택 A에 가능한 많이 유지)  `markup_head` : markup의 시작 요소
    
    - 크기 순 : 스택 A에 들어 있는 이전 요소보다 크면 스택에 넣음
        
        `opt_markup_stack(stack_gt, &markup_stack_gt);`
        
        ex) `markup_head` = 2
        
        | 숫자 | 인덱스 | 스택 A에 유지 |
        | --- | --- | --- |
        | 2 | 1 | True |
        | 1 | 0 | False |
        | 3 | 2 | True |
        | 6 | 4 | True |
        | 5 | 3 | False |
        | 8 | 5 | True |
        
        ex) `markup_head` = 1
        
        | 숫자 | 인덱스 | 스택 A에 유지 |
        | --- | --- | --- |
        | 2 | 1 | False |
        | 1 | 0 | True |
        | 3 | 2 | True |
        | 6 | 4 | True |
        | 5 | 3 | False |
        | 8 | 5 | True |
        
    - (연속적인)인덱스 순 : 가장 최근에 스택 A에 넣은 요소와 인덱스가 연속인 경우 스택에 넣음
        
        `opt_markup_stack(stack_index, &markup_stack_index);`
        
        ex) `markup_head` = 2
        
        | 숫자 | 인덱스 | 스택 A에 유지 |
        | --- | --- | --- |
        | 2 | 1 | True |
        | 1 | 0 | False |
        | 3 | 2 | True |
        | 6 | 4 | False |
        | 5 | 3 | True |
        | 8 | 5 | False |
        |  |  |  |
    

## 🥕  스택 A → 스택 B

```python
WHILE stack A has elements with "false" value in "Keep in Stack A" field
      IF sa (swap a) is needed
            perform sa (swap a) command
            update markup
      ELSE IF head element of stack A has "false" value in "Keep in Stack A" field
            perform pb (push b) command
      ELSE
            perform ra (rotate a) command
```

- IF sa (swap a) is needed :
    
    You have to perform `sa (swap a)` and then remake markup. We only have to update markup with chosen at previous steps parameters (as `markup_head`).
    
    Then we have to compare how many elements will be kept in stack A with performed `sa (swap a)` and without it.
    
    If after performing `sa (swap a)` more elements will be kept, it means that there is a reason to do it.
    
    After all we have to unmake `sa (swap a)` and return result of our calculations.
    
- swap a 가 필요한가:
sa를 수행하여 기존의 markup에 갱신한다. 항상 갱신하는 것은 아니고 sa를 수행했을 때 (수행하지 않았을 때 보다) 스택에 들어있는 요소의 개수가 더 많은 경우에만 해당한다. 그렇지 않은 경우 기존의 markup으로 되돌린다.

## 🥕  스택 B → 스택 A

### pseudocode

```python
WHILE stack B is not empty
      choose element in stack B for moving to stack A
      move stack A and stack B to prepare them for pa (push a) with chosen element
      perform pa (push a) command
```

- How to choose element in stack B for moving to stack A?
    
    We have to calculate how many commands we need to perform for moving element from stack B to the top of its stack and how many commands we need to perform for moving suitable element from stack A to the top of its stack.
    
    We have to calculate this value for each element in stack B and then choose element with the smallest calculated value and move it to stack A.
    
- 스택 A로 옮길 요소를 어떻게 결정하는가:
스택 B에 있는 각 요소에 대해서 스택 A로 옮기는데에 필요한 명령어의 개수를 계산한다

## 🥕  스택 A 정렬

가장 작은 요소가 스택의 가장 위에 올때까지 움직인다(회전) → ra / rra 

## 🥕  코드 설명

- 메인함수(push_swap.c)
    
    ```c
    int		main(int argc,
    			char **argv)
    {
    	t_stack				*stack_index;
    	t_stack				*stack_gt;
    	t_command_list		*commands_index;
    	t_command_list		*commands_gt;
    
    	if (argc >= 2)
    	{
    		check_dups((stack_index = parse(argc, argv)));
    		
    		index_stack(stack_index);
    		opt_markup_stack(stack_index, &markup_stack_index);
    		commands_index = **solve**(stack_index, &markup_stack_index);
    		free_stack(stack_index);
    		
    		index_stack(stack_gt = parse(argc, argv));
    		opt_markup_stack(stack_gt, &markup_stack_gt);
    		commands_gt = **solve**(stack_gt, &markup_stack_gt);
    		free_stack(stack_gt);
    		
    		print_commands((commands_index->size < commands_gt->size) ?
    			commands_index : commands_gt);
    		free_command_list(commands_index);
    		free_command_list(commands_gt);
    	}
    	else
    		ft_putendl(ERR_PS_USAGE);
    	return (0);
    }
    ```
    
- 알고리즘 수행 파트(solve.c)
    
    ```c
    t_command_list	*solve(t_stack *a_stack,
    									size_t (*markup_stack)(t_stack *, t_stack_elem *))
    {
    	t_command_list	*command_list;
    	t_stack			*b_stack;
    
    	command_list = init_command_list();
    	b_stack = init_stack();
    	solve_a(a_stack, b_stack, markup_stack, command_list); //A -> B
    	solve_b(a_stack, b_stack, command_list); // B->A
    	align_a(a_stack, command_list); // A정렬
    	free_stack(b_stack);
    	return (command_list);
    }
    ```
    

---

- 참고자료
    
    [https://github.com/VBrazhnik/Push_swap/wiki/Algorithm#how-to-choose-element-in-stack-b-for-moving-to-stack-a](https://github.com/VBrazhnik/Push_swap/wiki/Algorithm#how-to-choose-element-in-stack-b-for-moving-to-stack-a)