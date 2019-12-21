# 개요
Node Split 이 일어나기 전 Distribution 을 통해 Left Node 의 keysNum 과 order 를 비교하여, 

빈 공간을 확인 및 distribute 수행으로 Memory 활용 효율을 높이는 코드 작성. 

(단 , 재분배는 하나의 계층에서만 일어나며 부모가 같고 왼쪽 인접노드에만 재분배 가능)

### 배경 지식
기본 B+ tree의 insert 과정은 사이트 참고
( https://potatoggg.tistory.com/174 )  

각 페이지는 하나의 node/slot을 가지고 있으며, 노드는 key/rid 정보를 가지고 있다

인터너 노드의 key는 leafnode를 찾아가는 index역할을 한다

### 알고리즘
1. insert가 실패 할 경우 split or redistribute 중 하나를 실행해야 한다
2. split하기 전 redistribute가 가능한지 확인한다

    2-1) root node이면 무조건 split

    2-2) this node가 가장 왼쪽의 node이면 무조건 split

    2-3) sibling 노드가 같은 부모인지 확인

    2-4) sibling 노드에 자리가 있는지 확인

3. 가능하다면 redistribution

    3-1) this node의 가장 왼쪽의 노드를 sibling 노드의 가장 오른쪽에 insert

    3-2) this node의 가장 왼쪽 노드 삭제

    3-3) 부모의 가장 오른쪽 key값을 this node의 바뀐 가장 왼쪽 key값으로 수정

    3-4) 실패했던 data 재 입력

4. 불가하다면 split 후 재 입력

# 수정 코드
* ### create distribution function at ix_btnode

<img src="https://github.com/kimhyoil/Hanyang-University-Course/blob/master/B%2Btree%20redistribute%20at%20Redbase/Distribution%20function.PNG">

* ### update insert_entry function at ix_indexhandler

<img src="https://github.com/kimhyoil/Hanyang-University-Course/blob/master/B%2Btree%20redistribute%20at%20Redbase/insert%20method1.PNG">

<img src="https://github.com/kimhyoil/Hanyang-University-Course/blob/master/B%2Btree%20redistribute%20at%20Redbase/insert%20method2.PNG">

# 결과

<img src="https://github.com/kimhyoil/Hanyang-University-Course/blob/master/B%2Btree%20redistribute%20at%20Redbase/result.PNG">

# 참고사항
위 과제는 정성운, 윤세령 학생과 함께하여 코드가 매우 유사합니다.
