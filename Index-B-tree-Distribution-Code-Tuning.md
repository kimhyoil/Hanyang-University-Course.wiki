# 개요
Node Split 이 일어나기 전 Distribution 을 통해 Left Node 의 keysNum 과 order 를 비교하여, 

빈 공간을 확인 및 distribute 수행으로 Memory 활용 효율을 높이는 코드 작성. 

배경지식
index B+ tree structure


# 수정 코드
* ### Redistribution code at ix_btnode

<img src="https://github.com/kimhyoil/Hanyang-University-Course/blob/master/B%2Btree%20redistribute%20at%20Redbase/Distribution%20function.PNG">

* ### check that redistribution is possible code at ix_indexhandler

<img src="https://github.com/kimhyoil/Hanyang-University-Course/blob/master/B%2Btree%20redistribute%20at%20Redbase/insert%20method1.PNG">

<img src="https://github.com/kimhyoil/Hanyang-University-Course/blob/master/B%2Btree%20redistribute%20at%20Redbase/insert%20method2.PNG">

# 결과

<img src="https://github.com/kimhyoil/Hanyang-University-Course/blob/master/B%2Btree%20redistribute%20at%20Redbase/result.PNG">

# 참고사항
위 과제는 정성운, 윤세령 학생과 함께하여 코드가 매우 유사합니다.
