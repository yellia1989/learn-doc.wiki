1、连接关闭
* Close 关闭读写
* CloseRead 关闭读
* CloseWrite 关闭写

2、连接关闭后对读写的影响
|客户端关闭|客户端读|客户端写|服务器读|服务器写|
|-|-|-|-|-|
|CloseRead|read EOF|正常|正常|正常（只是写到os缓存，客户端收不到）|
|CloseWrite|正常|use of closed network|read EOF|正常|
|Close|use of closed network|use of closed network|read EOF|write: broken pipe|

<table>
   <tr>
      <th>客户端操作</th>
      <th>客户端先读</th>
      <th>客户端再写</th>
      <th>客户端先写</th>
      <th>客户端再读</th>
      <th>服务器先读</th>
      <th>服务器再写</th>
      <th>服务器先写</th>
      <th>服务器再读</th>
   </tr>
   <tr>
      <th rowspan="2">CloseRead</th>
      <td>read EOF</td>
      <td>正常</td>
      <td>正常</td>
      <td>read EOF</td>
      <td>正常</td>
      <td>write不报错，但是观察sock的的os write buf没有写入</td>
      <td>write不报错，但是观察sock的的os write buf没有写入</td>
      <td>正常</td>
   </tr>
   <tr>
      <td colspan="2">cli->svr ESTABLISHED svr->cli ESTABLISHED</td>
      <td colspan="2">cli->svr ESTABLISHED svr->cli ESTABLISHED</td>
      <td colspan="2">cli->svr ESTABLISHED svr->cli ESTABLISHED</td>
      <td colspan="2">cli->svr ESTABLISHED svr->cli ESTABLISHED</td>
   </tr>
   <tr>
      <th rowspan="2">CloseWrite</th>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <th rowspan="2">Close</th>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
   </tr>
   <tr>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
   </tr>
</table>

3、netstat统计的在客户端关闭连接的情况下，服务器不同时机调用read和write对socket的状态的影响。  
**MacOS**
* client主动调用close关闭连接  
  . server端不调用read和write  
tcp4       0      0  127.0.0.1.8888         127.0.0.1.53264        CLOSE_WAIT   
tcp4       0      0  127.0.0.1.53264        127.0.0.1.8888         FIN_WAIT_2  
  . server端先调用了read但没有调用write  
tcp4       0      0  127.0.0.1.8888         127.0.0.1.53264        CLOSE_WAIT   
tcp4       0      0  127.0.0.1.53264        127.0.0.1.8888         FIN_WAIT_2  
  . server端先调用了read再调用了write  
连接被重置了  
  . server端先调用了write  
连接直接被重置了  