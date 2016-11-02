#DBSQLiteOpenHelper             // SQLite로 다시 분류하여 작성 
푸드트럭과 지도 데이터를 관리할 데이터베이스의 생성, 버전을 관리하는 클래스 

SQLiteOpenHelper를 상속한다.

###OnCreate
db를 매개변수로 한다. 해당 db가 존재 하지 않으면 onCreate 매서드가 call된다. 
초기에 테이블을 생성하는 작업이나 기본 데이터들을 초기화 한다.

###OnUpgrate
db에 변동사항이 있는 경우에 발생하는 메서드
version 매개변수로 구분한다.

##사용 
1. DBSQLiteOpenHelper, SQLiteDatabase 를 이용하여 db객체와 helper객체 연결 (try-catch 이용 할 것)
helper = db.getWritableDatabase();
// db에 읽고 쓸수 있는 권한을 가져오는 메서드 getReadableDatabase()는 '읽기'만 가능함
db의 권한 얻어오면서 해당 db가 존재 하지 않으면 helper의 onCreate 메서드 실행됨.

***
#Bitmap Handling
***
#




