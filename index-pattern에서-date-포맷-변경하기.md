참조사이트
https://discuss.elastic.co/t/json-input-converting-minutes-to-minutes-and-seconds/100845
JSON 입력 : 분을 분 및 초로 변환

{
"script": {
"inline1": "doc [ 'serveAvg']. value / 60",
"lang": "painless"
}
