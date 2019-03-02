# Java에서 기본적으로 제공하는 어노테이션 종류

* @Override<br/>
선언한 메서드가 오버라이드 되었다는 것을 나타냅니다.
만약 상위(부모) 클래스(또는 인터페이스)에서 해당 메서드를 찾을 수 없다면 컴파일 에러를 발생 시킵니다.

* @Deprecated<br/>
해당 메서드가 더 이상 사용되지 않음을 표시합니다.
만약 사용할 경우 컴파일 경고를 발생 키십니다.

* @SuppressWarnings<br/>
선언한 곳의 컴파일 경고를 무시하도록 합니다.

* @SafeVarargs<br/>
Java7 부터 지원하며, 제너릭 같은 가변인자의 매개변수를 사용할 때의 경고를 무시합니다.

* @FunctionalInterface<br/>
Java8 부터 지원하며, 함수형 인터페이스를 지정하는 어노테이션입니다.
만약 메서드가 존재하지 않거나, 1개 이상의 메서드(default 메서드 제외)가 존재할 경우 컴파일 오류를 발생 시킵니다.

# 메타 어노테이션의 종류

* @Retention<br/>
자바 컴파일러가 어노테이션을 다루는 방법을 기술하며, 특정 시점까지 영향을 미치는지를 결정합니다.
종류는 다음과 같습니다.

    * RetentionPolicy.SOURCE : 컴파일 전까지만 유효. (컴파일 이후에는 사라짐)
    * RetentionPolicy.CLASS : 컴파일러가 클래스를 참조할 때까지 유효.
    * RetentionPolicy.RUNTIME : 컴파일 이후에도 JVM에 의해 계속 참조가 가능. (리플렉션 사용)

* @Target<br/>
어노테이션이 적용할 위치를 선택합니다.
종류는 다음과 같습니다.<br/>

    * ElementType.PACKAGE : 패키지 선언
    * ElementType.TYPE : 타입 선언
    * ElementType.ANNOTATION_TYPE : 어노테이션 타입 선언
    * ElementType.CONSTRUCTOR : 생성자 선언
    * ElementType.FIELD : 멤버 변수 선언
    * ElementType.LOCAL_VARIABLE : 지역 변수 선언
    * ElementType.METHOD : 메서드 선언
    * ElementType.PARAMETER : 전달인자 선언
    * ElementType.TYPE_PARAMETER : 전달인자 타입 선언
    * ElementType.TYPE_USE : 타입 선언

* @Documented<br/>
해당 어노테이션을 Javadoc에 포함시킵니다.

* @Inherited<br/>
어노테이션의 상속을 가능하게 합니다.

* @Repeatable<br/>
Java8 부터 지원하며, 연속적으로 어노테이션을 선언할 수 있게 해줍니다.


***


* 송원석<br/>
어노테이션은 그냥 문서일 뿐이며, 자바에서 제공하는 리플렉션 기술과 결합이 됬을 때 기능으로써 활용할 수 있다.
어노테이션은 코딩을 좀더 간결하게 해주며, 새로운 패턴을 제시해 줬으며, 기존 디자인패턴과 결합이 됬을 때 엄청 강력한 기능을 발휘할 것으로 보인다.

* 심순우<br/>
어노테이션은 기본값을 지정하거나, 제약조건을 얻는 용도로 사용 될 수 있다

* 유희식<br/>
어노테이션은 주석처럼 다른 개발자에서 정보를 제공하는 메타데이터일 수도 있고, 리플렉션을 통해 동적인 객체를 만들 수 있다.
