#DBSQLiteOpenHelper
푸드트럭과 지도 데이터를 관리할 데이터베이스의 생성, 버전을 관리하는 클래스 
SQLiteOpenHelper를 상속한다.

###OnCreate
db를 매개변수로 한다. 해당 db가 존재 하지 않으면 onCreate 매서드가 call된다. 
초기에 테이블을 생성하는 작업이나 기본 데이터들을 초기화 한다.

###OnUpgrate
db에 변동사항이 있는 경우에 발생하는 메서드
version 매개변수로 구분한다.

