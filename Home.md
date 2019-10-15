## PMT에 scrambling_descriptor 추가하는 기능 구현
- ##### 필드 스트림에서 H/E 세팅이 잘못되어 해당 채널이 CSA3로 encryption 되어 있음에도 불구하고 scrambling_descriptor가 있지 않은 경우에, 수동으로 scrambling_descriptor를 추가하기 위하여 PMT 플러그인에 scrambling_descriptor 추가 기능을 구현하였다.
- ##### 아래 예와 같이 CAS 채널에 대하여 scrambling_descriptor(scrambling_mode=3)를 추가할 수 있다.
  `$ tsp -I file input.ts -P pmt --service 0x65 --add-scrambling-descriptor 3 -P pmt --service 0x66 --add-scrambling-descriptor 3 -P pmt --service 0x67 --add-scrambling-descriptor 3 -P pmt --service 0x68 --add-scrambling-descriptor 3 -O file output.ts`

## NIT의 original_network_id 값 변경하는 기능 구현
- ##### 기본적으로 NIT의 network_id 값 변경, SDT의 original_network_id 값 변경은 가능한데, NIT의 original_network_id 값 변경 기능은 없는 상태여서 이를 구현하였다.
- ##### 아래 예와 실행하면 NIT, SDT의 network_id, original_network_id 값을 원하는 값으로 변경할 수 있다. (아래 예에서는 모두 91)
  `$ tsp -I file input.ts -P nit --network-id 91 -P nit --original-network-id 91 -P sdt --original-network-id 91 -O file output.ts`
