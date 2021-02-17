
document_type으로 구분하기
=====
https://dgkim5360.tistory.com/entry/managing-multiple-heterogeneous-inputs-on-filebeat-and-logstash
출처: https://dgkim5360.tistory.com/entry/managing-multiple-heterogeneous-inputs-on-filebeat-and-logstash [개발새발로그]

filebeat과 logstash에서 여러 다양한 input 다루기

먼저 filebeat의 설정 파일인 filebeat.yml을 다음과 같이 변경한다.

filebeat.prospectors:
    - input_type: log
        path:
            - /path/to/apache/access.log
        document_type: apache
    - input_type: log
        path:
            - /path/to/db/mydb.log
        document_type: postgres
output.logstash:
    hosts: [ "localhost:5044" ]

바뀐 점은? filebeat.prospector를 하나 더 추가한 것이다. - 기호를 구분으로 여러 prospector 설정을 할 수 있다. 또 한 가지 중요한 점은 document_type를 설정한 것이다. 여기서 설정한 document_type는 logstash에서 [type] 변수로 활용할 수 있다. 


이제 logstash 설정 파일 my-pipeline.conf을 바꿔보자.
-----
input {
    beats {
        port => "5044"
    }
}
filter {
    if [type] == "apache" {
        # YOUR CUSTOM FILTERS FOR APACHE LOG ...
    }
    else if [type] == "postgres" {
        # YOUR CUSTOM FILTERS FOR POSTGRESQL LOG ...
    }
}
output {
    if [type] == "apache" {
        # YOUR CUSTOM OUTPUT FOR APACHE LOG ...
    }
    else if [type] == "postgres" {
        # YOUR CUSTOM OUTPUT FOR POSTGRESQL LOG ...
    }
}
filebeat가 지정한 document_type을 logstash에서는 [type] 변수로 이어받게 된다. 하나의 filebeat가 두 가지 document_type를 가진 로그 내용을 주도록 설정해 놨으니까 logstash의 input은 filebeat 하나인 것은 변함 없다. 그 이후의 filter와 output 부분에서 filebeat가 지정한 type 별로 다른 동작을 설정한 것이다.
실제로 원하는 output이 모두 들어가는 지 확인해보자. 원하는 대로 되지 않았다면, 공식 문서 등을 살펴 보면서 차근차근 되짚어보자... ㅎㅎ 빠팅


=====
소스 2개 파일비트 전송
-type이 아니고 tags로 구분하는 case
=====
https://stackoverflow.com/questions/37684167/filebeat-and-logstash-data-in-multiple-different-formats

filebeat-multifile.yml // 컴퓨터에 설치된 파일 비트

filebeat.inputs:
- type: log
  tags: ["gunicorn"]
  paths:
    - "/home/hduser/Data/gunicorn-100.log"

- type: log
  tags: ["apache"]
  paths:
    - "/home/hduser/Data/apache-access-100.log"

output.logstash:
  hosts: ["0.0.0.0:5044"] // target logstash IP

---
gunicorn-apache-log.conf // 다른 컴퓨터에 설치된 로그 숨김

input {
  beats {
    port => "5044"
    host => "0.0.0.0" 
  }
}

filter {
    if "gunicorn" in [tags] {
        grok {
            match => { "message" => "%{USERNAME:u1} %{USERNAME:u2} \[%{HTTPDATE:http_date}\] \"%{DATA:http_verb} %{URIPATHPARAM:api} %{DATA:http_version}\" %{NUMBER:status_code} %{NUMBER:byte} \"%{DATA:external_api}\" \"%{GREEDYDATA:android_client}\"" }
            remove_field => "message"
        }
    }
    else if "apache" in [tags] {
        grok {
            match => { "message" => "%{IPORHOST:client_ip} %{DATA:u1} %{DATA:u2} \[%{HTTPDATE:http_date}\] \"%{WORD:http_method} %{URIPATHPARAM:api} %{DATA:http_version}\" %{NUMBER:status_code} %{NUMBER:byte} \"%{DATA:external_api}\" \"%{GREEDYDATA:gd}\" \"%{DATA:u3}\""}
            remove_field => "message"
        }

    }
}

output {
    if "gunicorn" in [tags]{
        stdout { codec => rubydebug }

        elasticsearch {
        hosts => [...]
        index => "gunicorn-index"
        }

    }
    else if "apache" in [tags]{
        stdout { codec => rubydebug }

        elasticsearch {
             hosts => [...]
             index => "apache-index"
        }
    }
}

======