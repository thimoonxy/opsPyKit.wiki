 - [ ] **Final Target:**
To enable every func in http://tool.chinaz.com/Tools/subnetmask

---
- [x] 网络和IP地址计算器 - 左   -   ip2network_address(ip, net)
> **Input:**
- ip
- cidr
1.  - [x] avail host number
2.  - [x] network address
```
def subnet_correct(ip, postfix='32'):
    """
    This func corrects wrong subnet, e.g.
    if found 10.69.231.70/29, it'll be corrected to 10.69.231.64
    """
```
3.  - [x] 1st avail ip
4.  - [x] last avail ip
5.  - [x] broadcast address
---
- [ ] 网络和IP地址计算器 - 右
> **Function 1 Input:**
- ip
- hosts numbers
1. - [ ] dotted dec. mask/cidr
2. - [ ] subnet numbers
3. - [ ] details list for each subnet
    - network address
    - 1st avail ip
    - last avail ip
    - broadcast address
> **Function 2 Input:**
- ip
- subnet numbers
1. - [ ] dotted dec. mask/cidr
2. - [ ] details list for each subnet
    - network address
    - 1st avail ip
    - last avail ip
    - broadcast address
3. - [ ] host numbers

---
- [x] 子网掩码转换器（位点分十进制格式)
> **Input:**
- cidr
1. - [x] cidr2mask
2. - [x] cidr2Hex

---
- [x] 通过主机数量计算掩码地址转换器        -  hostnumber2cidr
> **Input:**
- hosts numbers we need
1. - [x] cidr
2. - [x] dotted dec. mask                   - ipmask2network_address(ip, mask)[1]
3. - [x] avail hosts number                 - ipmask2network_address(ip, mask)[0]

---
- [x] 网络/节点计算器       - def ipmask2network_address(ip, mask)
> **Input:**
- dotted dec. mask
- ip
1. - [x] network address
2. - [x] broadcast address
3. - [x] avail hosts number

---
- [x] TCP/IP 进制转换器
> **Input:**
- ip
1. - [x] ip2binlist
2. - [x] ip2hexlist
3. - [x] binlist2ip
4. - [x] binlist2hexlist
5. - [x] hexlist2ip
6. - [x] hexlist2binlist

---
- [x] 十进制子网掩码逆算器   -  def mask2complement_bin_list(mask='255.255.255.0')
> **Input:**
- dotted dec. mask
- [x]  one-complement code mask

---
- [x] ~~掩码转换到网络可用地址的数量~~  -  duplicated with ip2network_address(ip, cidr)
> **Input:**
- cidr
1. - [x] ~~avail hosts numbers~~
2. - [x] all hosts numbers (+2: net, broadcast)
3. - [x] ~~dotted dec. mask~~
 
---
- [x] 十进制子网掩码换算器
> **Input:**
- dotted dec. mask
- [x] mask2cidr

```
def mask2cidr(mask='255.255.255.0'):
    '''
    1.  '255.11111.266.4' to '255.255.255.0' to 24
    2.  '255.128.255.0'  to 9
    '''
```


