## Purpose
This page is to elaborate on the steps that was used to test how well the Flero++_FPM works with multiple threads. The main objective is to figure out what roadblocks we may see in future in the future for multi-threaded implementation.

### Pool of threads with separate endpoints
I modified the source code so multiple threads would be using separate endpoints.
```
void handler_job1 (const unsigned int port, const std::string endpoint, 
                                            const std::string basename) {
    FCGIHandler handler{port};
    // Add some endpoint mappings
    handler.add_endpoint(endpoint, basename);
    // Start accepting connections (blocking)
    handler.accept();
}
int main (int argc, char **argv) {
    auto t1 = std::thread(handler_job1, 50001, "/hello.elf", "HelloWorldView");
    auto t2 = std::thread(handler_job1, 50002, "/time.elf", "TimeView");
    std::vector<std::thread> vecThread; 
    vecThread.push_back(std::move(t1));
    vecThread.push_back(std::move(t2));
    for (auto& thread : vecThread) {
        thread.join();
    }
}
```
*This code was a small mock up and should be implemented with for loops for further testing*

The Apache config was also modified to handle these end points.
```
<IfModule proxy_module>
        ProxyPassMatch hello.elf fcgi://127.0.0.1:50001/var/www/html/$1
        ProxyPassMatch time.elf fcgi://127.0.0.1:50002/var/www/html/$1
</IfModule>
```
#### Results
With these changes to the config file and source code I started the program and server. Using `curl http://localhost:8080/hello.elf` and `curl http://localhost:8080/time.elf` the webpages responded with their respective outputs and responded with a 200 code. This technique was used with more threads with the same results. Modifying source code and curling again does not change this result.

### Pool of threads with the same endpoint
A similar approach was done in this test. The source code was modified so multiple threads would serve the same endpoint. This design being used to load balance.

```
void handler_job1 (const unsigned int port, const std::string endpoint, 
                                            const std::string basename) {
    FCGIHandler handler{port};
    // Add some endpoint mappings
    handler.add_endpoint(endpoint, basename);
    // Start accepting connections (blocking)
    handler.accept();
}

int main (int argc, char **argv) {
    auto t1 = std::thread(handler_job1, 50001, "/hello.elf", "HelloWorldView");
    auto t2 = std::thread(handler_job1, 50002, "/hello.elf", "HelloWorldView");
    auto t3 = std::thread(handler_job1, 50003, "/hello.elf", "HelloWorldView");
    auto t4 = std::thread(handler_job1, 50004, "/hello.elf", "HelloWorldView");
    auto t5 = std::thread(handler_job1, 50005, "/hello.elf", "HelloWorldView");
    std::vector<std::thread> vecThread; 
    vecThread.push_back(std::move(t1));
    vecThread.push_back(std::move(t2));
    vecThread.push_back(std::move(t3));
    vecThread.push_back(std::move(t4));
    vecThread.push_back(std::move(t5));
    for (auto& thread : vecThread) {
        thread.join();
    }
```
*This code was a small mock up and should be implemented with for loops for further testing*

The Apache server config and build Dockerfile was also modified in this test, so it may be able to use the load balance feature in Apache

#### Config
```
<IfModule proxy_module>
	<Proxy "balancer://mycluster">
                BalancerMember fcgi://127.0.0.1:50001 loadfactor=1
                BalancerMember fcgi://127.0.0.1:50002 loadfactor=1
                BalancerMember fcgi://127.0.0.1:50003 loadfactor=1
                BalancerMember fcgi://127.0.0.1:50004 loadfactor=1
                BalancerMember fcgi://127.0.0.1:50005 loadfactor=1
	</Proxy>
</IfModule>
<Files hello.elf>
                SetHandler "proxy:balancer://mycluster"
</Files>
```

#### Dockerfile
```
RUN apt-get update && apt-get install -y build-essential libapache2-mod-fcgid apache2-dev libfcgi-dev && a2enmod ssl && a2enmod proxy && a2enmod proxy_balancer && a2enmod lbmethod_byrequests
````
### Results
With these changes I started to test Flero++_fpm. Single client requests were stable and consistent. As before `curl` was used to request the webpage. Issues started to occur when parallel requests were used. The multiple requests were tested with `threadTest/threadTest.sh` on the [thread-concept branch](https://gitlab.csi.miamioh.edu/2023-capstone/FastCGI_Webserver_Plugin/fastcgi-webserver-plugin-project/-/tree/thread-concept). This script would send out 5 requests in parallel with `xargs` and `curl`. The requests were very stable when source files are not changed, but when the source files change and the parallel requests come in, the page does not generate any output, but does respond with 200 code. 
The issue is not completely clear yet, but it is suspected that there are some problems arising with the threads trying to recompile the same file and creating a data race condition.

#### Potential Solutions
Some potential solutions for the data-race condition.
- Using semaphore to lock a file 
- Use shared data to verify that file is not being compiled at that moment
- All threads use one compile process?