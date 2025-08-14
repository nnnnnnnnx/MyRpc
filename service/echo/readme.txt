sed -i 's/\r$//' pbcodegen.sh

curl --location --request POST 'http://127.0.0.1:1693/index' --header 'service_name: Echo' --header 'rpc_name: EchoMySelf' --data-raw '{"message" : "hello world"}'


protoc -I./proto -I../../protocol --cpp_out=./proto echo.proto

myrpcc -proto echo.proto 


myrpct -service_name Echo -rpc_name EchoMySelf -json '{"message" : "hello"}' -t -c