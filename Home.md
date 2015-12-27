buffer_pool的出现是为了有效复用内存，缓解gc压力。在设计的时候，参考了nginx的pool管理机制。初始化多个pool，构成一个pool池，pool池中的pool可以循环使用。每个pool，容量相同，请求中需要的内存，从pool中按需获取。


***
<br/>//example
<br/>package main
<br/>import "fmt"
<br/>import "buffer_pool"

<br/>func main() {
    <br/>// alloc pool
    <br>pool := buffer_pool.Get()
    <br/>// alloc byte slice
    <br/>buf := pool.GetByteSlice(100)
    <br/>buf[0] = 'a' 
    <br>fmt.Println(b)
}