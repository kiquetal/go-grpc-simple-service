# Go gRPC Simple Service

This project demonstrates a simple Go gRPC service with a server and a client, based on a `hello.proto` definition.

## File Structure

```
.go-grpc-simple-service/
├── client/
│   └── main.go
├── go.mod
├── go.sum
├── hello.proto
├── helloworld/
│   ├── hello.pb.go
│   └── hello_grpc.pb.go
└── server/
    └── main.go
```

## Operations Performed

1.  **Updated `hello.proto`**: Added `option go_package = "./helloworld";` to the `hello.proto` file to ensure correct Go package generation.

    ```protobuf
    syntax = "proto3";
    package helloworld;

    option go_package = "./helloworld";

    service Greeter {
        rpc SayHello (HelloRequest) returns (HelloReply) {}
    }

    message HelloRequest {
        string name = 1;
    }

    message HelloReply {
        string message = 1;
    }
    ```

2.  **Generated Go gRPC Code**: Used `protoc` to generate Go source files (`hello.pb.go` and `hello_grpc.pb.go`) from `hello.proto` into the `helloworld/` directory.

    ```bash
    
 	protoc --go_out=./helloworld --go_opt=paths=source_relative --go-grpc_out=./helloworld --go-grpc_opt=paths=source_relative hello.proto

 ```
3.  **Created `server/main.go`**: Implemented the gRPC server that listens on port `50051` and responds to `SayHello` requests.

4.  **Created `client/main.go`**: Implemented a gRPC client that connects to the server and sends a `SayHello` request, printing the response.

5.  **Initialized Go Module and Managed Dependencies**: Ran `go mod init` (if not already initialized) and `go mod tidy` to initialize the Go module and fetch necessary gRPC and Protobuf dependencies.

    ```bash
    go mod init go-grpc-simple-service
    go mod tidy
    ```

## How to Run

To run this simple gRPC service:

1.  **Navigate to the project root directory:**
    ```bash
    cd /mydata/codes/2025/go-grpc-simple-service
    ```

2.  **Start the gRPC server:**
    Open your first terminal and run:
    ```bash
    go run server/main.go
    ```
    You should see output similar to:
    ```
    2025/11/01 12:34:56 server listening at [::]:50051
    ```

3.  **Run the gRPC client:**
    Open a second terminal and run:
    ```bash
    go run client/main.go
    ```
    This will send a request with the name "world". You should see output similar to:
    ```
    2025/11/01 12:35:01 Greeting: Hello world
    ```

    You can also provide a custom name as an argument:
    ```bash
    go run client/main.go Gemini
    ```
    Which will output:
    ```
    2025/11/01 12:35:05 Greeting: Hello Gemini
    ```
