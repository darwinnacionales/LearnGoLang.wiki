# ProtoBuf Installation

To install in MacOS, using Homebrew:

```
$ brew install protobuf
$ protoc --version  # Ensure compiler version is 3+
```

# Protocol Compiler Plugin

1. Install the protocol compiler plugin for Go (protoc-gen-go) using the following command:

```
$ export GO111MODULE=on  # Enable module mode
$ go get github.com/golang/protobuf/protoc-gen-go
```

2. Update your PATH so that the protoc compiler can find the plugin:

```
$ export PATH="$PATH:$(go env GOPATH)/bin"
```

# grpcurl Installation

To install in MacOS, using Homebrew:

```
$ brew install grpcurl
```