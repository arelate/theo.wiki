## tl;dr;

- Install [latest version of Go](https://go.dev/doc/install)
- Run `GOEXPERIMENT=jsonv2 go install github.com/arelate/theo@latest`
- Make sure ~/go/bin is in the PATH environment variable or run with `~/go/bin/theo`

## Installing on macOS/Linux

To install `theo` you'll need Go installed on your machine. Please follow [official instructions](https://go.dev/doc/install) to do that. You might want to verify that Go binaries folder is part of your PATH or you'll need to navigate to `~/go/bin` to run it.

When Go is properly installed, you can then run `GOEXPERIMENT=jsonv2 go install github.com/arelate/theo@latest` to install the latest available version of `theo`.

## Installing on Steam Deck

At the moment `theo` doesn't provide binary distribution or other convenient ways to be installed on a Steam Deck. It can be used on a Steam Deck with the following steps:

- Use any computer with Go installed - doesn't matter what operating system, all you need is a recent Go version
- Clone the project and navigate to the source code folder
- Compile for Steam Deck: `GOOS=linux GOARCH=amd64 go build -o theo`
- Copy `theo` to a Steam Deck. Doesn't really matter where as `theo` will detect it's own location and will function correctly. For convenience you might consider putting the binary in the `theo` state folder (~/.local/share/theo)
- Navigate to that location with a terminal application of your choice and make `theo` executable `chmod +x theo`
- (You are ready to use `theo`!)
- Run `theo` commands with `./theo` or add that location to your PATH