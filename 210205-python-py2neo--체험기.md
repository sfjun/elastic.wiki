[python 작업]

konlpy 연결
---
from konlpy.tag import Okt
okt = Okt()

품사 추출
---
sent = '아버지가 방에 들어가신다'
okt_pos = okt.pos(sent)

---

연결
---
from py2neo import *
graph = Graph("bolt://localhost:7687", auth=("neo4j", "gd00!"))
tx = graph.begin()

노드 생성
---
for i in okt_pos:
    query= F"MERGE (:{i[1]} {{ name: '{i[0]}'}})"    
    r = graph.run(query)
    print(r.data())    

관계 생성
---
for idx, val in enumerate(okt_pos):
    if idx != 0:
        query= F"MATCH (a), (b) WhERE a.name='{okt_pos[idx-1][0]}' and b.name = '{okt_pos[idx][0]}'  CREATE (a)-[:NEXT]->(b)" 
        r = graph.run(query)
        print(r.data())


dictionary 넘기기
==============================

dict 만들기
---
okt_dic = dict(okt_pos)
okt_mrph = okt.morphs(sent)
print(okt_dic)
print(okt_mrph)

dict merge
---
okt_dic['mrph'] = okt_mrph
print(okt_dic)


dict 일괄생성
---
query = "CREATE (u:User {{ {properties} }}) RETURN u"
parameters = okt_dic
properties = ', '.join('{0}: ${0}'.format(n) for n in parameters)
query2 = query.format(properties=properties)
print(query2)
