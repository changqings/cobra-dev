# cobra-dev

## cobra reference
- https://cobra.dev/docs/tutorials/first-cli/

```bash
go mod init my-cli
go get -u github.com/spf13/cobra@latest
go install github.com/spf14/cobra@latest

cobra-cli init
cobra-cli add serve

go build -o my-cli
./my-cli
```
## set slog level global
- see cmd/root.go::func setGlobalLogLevel(logLevelStr string) 
- before setting slog level, your should know
- init(subCommond) --> init(rootCommand) -->　main() -->  cmd.Execute()
- set slog level in rootCmd.PersistentPreRun()
- flag Parse --> PersistentPreRun --> Run ->  PersistentPostRun
- The *Run functions are executed in the following order:
	* PersistentPreRun()
	* PreRun()
	* Run()
	* PostRun()
	* PersistentPostRun()
- All functions get the same args, the arguments after the command name.
- The *PreRun and *PostRun functions will only be executed if the Run function of the current
- command has been declared.
- the example of slog level

## output
```txt
PS D:\github\cobra-dev> .\cobra-dev.exe 
A longer description that spans multiple lines and likely contains
examples and usage of using your application. For example:

Cobra is a CLI library for Go that empowers applications.
This application is a tool to generate the needed files
to quickly create a Cobra application.

Usage:
  cobra-dev [command]

Available Commands:
  completion  Generate the autocompletion script for the specified shell
  help        Help about any command
  serve       A brief description of your command

Flags:
  -h, --help         help for cobra-dev
      --log string   global log level
  -t, --toggle       Help message for toggle

Use "cobra-dev [command] --help" for more information about a command.
PS D:\github\cobra-dev> .\cobra-dev.exe  serve
{"time":"2025-08-25T22:40:33.5056189+08:00","level":"INFO","msg":"serve called"}
PS D:\github\cobra-dev> .\cobra-dev.exe  serve --log debug
{"time":"2025-08-25T22:40:37.5765634+08:00","level":"INFO","msg":"serve called"}
{"time":"2025-08-25T22:40:37.5872815+08:00","level":"DEBUG","msg":"serve called"}
```