# An easy to use RPC framework [rest_rpc](https://github.com/topcpporg/rest_rpc) released the first official version 

rest_rpc is a project created by the c ++ open source community ([purecpp.org] (http://purecpp.org)). It's developed using modern c++. The first version was released after several iterations and refactoring. rest_rpc is an easy to use, flexible, high-performance, cross-platform RPC framework. What  are the characteristics of rest_rpc, compared to other RPC frameworks which is developed by other large companies?

## Features

- RPC call just like **local function** call
- Easy to use: developers only need to focus on business
- Flexible: the serialization method can be freely customized, defalut surpport json，msgpack
- Supports synchronous and asynchronous calls

These features are also mentioned in the article of [The standards how to evaluate an easy to use RPC](http://blog.csdn.net/qicosmos/article/details/52386920). rest_rpc comply with these standards fully. There is no doubt that it's a really excellent RPC framework, and owns huge development and growth prospects.

The business logic processing of traditional network library is generally divided into the following five steps:

1. Receive nework data;
2. Unpack network data;
3. Call business logic;
4. Pack result;
5. Send data.

There's only one step if you use rest_rpc.

1. Call business logic(rest_rpc will do other tasks for you).

rest_rpc provides **one-stop service**. The other four steps are omitted altogether. Developers only need to focus on business logic, save much labor and worries!

The most important feature of rest_rpc is easy to use. The developers can invoke the RPC service interface just like the local call, only to focus on their own business logic, without understanding details of the framework or the network. rest_rpc is also very flexible, the developers can choose the way of serialization, and also support the custom serialization.

## Usage

Let's use a simple example to demonstrate how to use rest_rpc. The server provide an RPC service interface of int add(int a, int b). The Client get the result by RPC.

- Server side code:

		#include <rest_rpc/server.hpp>
		using namespace timax::rpc;
 
		int add(int a, int b)
		{
			return a + b;
		}

		int main()
		{
			using codec_type = msgpack_codec; // Select serialization, support json, msgpack, or other customized methods
			auto sp = std::make_shared<server<codec_type>>(port, thread_num); // create server
			
			// Register the business logic processing functions, support normal function, function object, lambda, std::function, or class member function. You can use anything, no restriction.
			sp->register_handler("add", add); 
	
			sp->start();
			std::getchar();		// replace with your server main loop
			sp->stop();
		}		
		
	
- Synchronous client side code

		#include <rest_rpc/client.hpp>
		using namespace timax::rpc;

		// Defines the call definition, check the grammar at compile time
		TIMAX_DEFINE_PROTOCOL(add, int(int, int));

		int main()
		{
			// Define synchronous client and msgpack serialization
			sync_client<msgpack_codec> client; 
			
			// C++ client only need to set the endpoint, no need to to create a connection manually
			auto endpoint = get_tcp_endpoint("127.0.0.1", port); 

			// C++ rpc call is type safe, the call function will check the parameter type at compile time, and supports secure implicit conversion of function parameters
			auto result = client.call(endpoint, add, 1, 2); 
			assert(result == 3);

			// Secure implicit type conversion, will convert float to int
			result = client.call(endpoint, add, 1.0, 2.0f);
			assert(result == 3);
		}

An RPC program is completed now. The codes of both server and client are very few，no more than 10 lines. Developers only need to focus on business logic, no need to concern for network or framework details. The framework is very easy to use, without any restrictions.

- Asynchronous client side code

#### A more complex example

This example will demonstrate the RPC interface which contains binary data. Some RPC framework need to do binary conversion, such as BASE64, if encounter binary data. Rest_rpc support the original binary data, without any conversion.

- Server side code

		#include <rest_rpc/server.hpp>
		using namespace timax::rpc;
		
		struct test
		{
			void compose(int i, const std::string& str, blob_t bl, double d)
			{
				std::cout << i << " " << str << " " << bl.data() << " " << d << std::endl;
			}
		};

		int main()
		{
			using codec_type = msgpack_codec; // Select serialization, support json, msgpack, users can can extend
			auto sp = std::make_shared<server<codec_type>>(port, thread_num); // create server

			test t;

			// use timax::bind to bind class memeber function
			sp->register_handler("compose", timax::bind(&test::compose, &t)); 
	
			sp->start();
			// ...
		}	

- Client side code

		#include <rest_rpc/client.hpp>
		using namespace timax::rpc;

		// Defines the call definition, check the grammar at compile time
		TIMAX_DEFINE_PROTOCOL(compose, void(int, const std::string&, blob_t, double));

		int main()
		{
			sync_client<msgpack_codec> client; // Define synchronous client type and msgpack serialization
			
			auto endpoint = get_tcp_endpoint("127.0.0.1", port); 

			client.call(endpoint, compose, 1, "test", blob_t("data", 4), 2.5); // so easy to use, rest_rpc does most of the work for you
		}

## Compile
rest_rpc needs c++ compiler which support c++14, sush as VS2015 on windwos, gcc 5.0+ on linux. And also need boost library 1.55+.

## Notice
The client needs to do exception handling because the RPC call may fail. There are many reasons, such as: the network between server and client is broken; server don't provide this RPC service; Server occures internal exception. In short, the rest_rpc framework throws error codes and error messages as exceptions. So it is better to catch exceptions outside the call.

		try
		{
			auto result = client.call(endpoint, client::add, 1, 2);
			assert(result == 3);
		}
		catch (timax::rpc::exception const& e)
		{
			std::cout << e.get_error_message() << std::endl;
		}

In addition, the server executes the business function in the io thread by default. If the user needs to perform a very time-consuming operation, rest_rpc provides an interface to perform business functions asynchronously.

		// .....
		namespace your_project
		{
			void some_task_takes_a_lot_of_time(double, int)
			{
				using namespace std::chrono_literals;
				std::this_thread::sleep_for(5s);
			}
		}
			
		int main()
		{
			// ....

			// Business functions do not block IO threads if register an asynchronous business function
			server->async_register_handler("time_consuming", 
				your_project::some_task_takes_a_lot_of_time);

			// ...
		} 

## Asynchronous client
Synchronous client will block the call thread, this reduces performance when simplifying the logic. rest_rpc also implements an asynchronous client which is easy to use.

- Asynchronous client example

		#include <rest_rpc/rpc.hpp>

		namespace client
		{
			TIMAX_DEFINE_PROTOCOL(add, int(int, int));
		}

		int main()
		{
			using namespace std::chorno_literals;

			// Export an asynchronous client that using msgpack serialization
			using async_client_t = timax::rpc::async_client<timax::rpc::msgpack_codec>;

			// server's IP address and port
			auto endpoint = get_tcp_endpoint("127.0.0.1", 9000);

			// asynchronous client instance
			async_client_t async_client;

			// Call RPC, use when_ok to register a success callback, use when_error to register a failure callback, and use timeout to set timeout time is 10 seconds
			async_client.call(endpoint, client::add, 1, 2).when_ok([](auto r)
			{
				std::cout << r << std::endl;
			}).when_error([](auto const& error)
			{
				std::cout << error.get_error_message() << std::endl;
			}).timeout(10s);

			std::getchar();
			return 0;
		}

- Asynchronous client's synchronous interface

Asynchronous client not only has asynchronous interface, but also has synchronous interface. So developers can choose when and where to block.

		#include <rest_rpc/rpc.hpp>

		namespace client
		{
			TIMAX_DEFINE_PROTOCOL(add, int(int, int));
		}

		int main()
		{
			// same code as asynchronous client before
			using namespace std::chorno_literals;
			using async_client_t = timax::rpc::async_client<timax::rpc::msgpack_codec>;
			auto endpoint = get_tcp_endpoint("127.0.0.1", 9000);
			async_client_t async_client;

			// RPC call will return a task, similar to std::future
			auto task = client.call(endpoint, client::add, 1, 2);

			// get function will block the call function until timeout or the result is return
			// do not run get in multiple threads, because get is not thread safe function
			try
			{
				auto result = taks.get();
				// do something with the result ...
			}
			catch(timax::rpc::exception const& error)
			{
				// the error from server, throw as exception to client, equivalent to pure asynchronous interface of when_error
				std::cout << error.get_error_message() << std::endl;
			}
			
			return 0;
		}

## Performance Testing
rest_rpc has very high performance. The following test result of add RPC service interface is using asynchronous client. Because RPC is the request-response model, so this is a ping-pong test include the business logic, data unpacking, business execution, data packing and sending process in fact.
![](https://github.com/topcpporg/rest_rpc/blob/master/bench.png)

Above test is run on a 12 core (2.4G Hz) 24-thread server, the CPU utilization is 63% when qps is 460,000.

## Code quality
The below picture is created by code quality detect tool.
![](https://github.com/topcpporg/rest_rpc/blob/master/code_check.png)
The code has good readability.

**If you need RPC only, then you can stop reading**。

If you have more expectations, please continue read.

## There is something else?
Yes, there are some special things. rest_rpc provides not only RPC function, but also more interesting features, such as publish-subscribe! Yes, you're not wrong, rest_rpc has pub/sub function. Why does RPC framework provides pub/sub function? In fact, RPC and the pub/sub is similar. RPC can be treat as a special pub/sub model, that is, the publishers and subscribers are their own. The pub/sub model can be treat as a special extension of the RPC, that is, the person initiating the RPC call and the person receiving the RPC call result is a different person. Based on these similarities, rest_rpc implement handy the pub/sub model by the way. Pub/Sub mode is also very simple to use, almost as RPC calls. The following is a pub/sub example.


- Server side code

		#include <rest_rpc/server.hpp>
		using namespace timax::rpc;
		
		int add(int a, int b)
		{
			return a + b;
		}

		int main()
		{
			using codec_type = msgpack_codec; // // Select serialization, support json, msgpack, users can can extend
			auto sp = std::make_shared<server<codec_type>>(port, thread_num); // create server

			// server provides add topic
			sp->register_handler("sub_add", &add, [sp](auto conn, auto r) 
			{
				sp->pub("sub_add", r);         // broadcast to all subscribers
			});
	
			sp->start();
			// .....
		}

- Pub client side code

Because of pub/sub mode's natural asynchronous properties, we only achieve this interface for the asynchronous client, synchronization client is not supported temporarily.

		#include <rest_rpc/client.hpp>
		using namespace timax::rpc;

		TIMAX_DEFINE_PROTOCOL(sub_add, int(int, int));

		int main()
		{
			// ......

			async_client<msgpack_codec> client; // define asynchronous client and msgpack serialization
			auto endpoint = get_tcp_endpoint("127.0.0.1", 9000);

			client.call(endpoint，sub_add, 1, 2); // pub is essentially an RPC call

			// .....
		}

- Sub client side code

		#include <rest_rpc/client.hpp>
		using namespace timax::rpc;

		TIMAX_DEFINE_PROTOCOL(sub_add, int(int, int));

		int main()
		{
			async_client<msgpack_codec> client;
			auto endpoint = get_tcp_endpoint("127.0.0.1", 9000);

			client.sub(endpoint, client::sub_add, [](int r)
			{
				std::cout << r << std::endl;
			});
			// ......
		}

Pub/Sub mode is so simple. Compared to other RPC frameworks, rest_rpc provides not only easy-to-use and flexible RPC interface, but also additional pub/sub capabilities. And pub/sub can be combined with RPC calls at any time, this make the rest_rpc more powerful.