## 1. build와 compile 차이.
>컴파일 : 소스코드 파일 등의 원시파일을 실행파일, 라이브러리 등의 Object 파일로 바꾸는 작업<br>
>빌드 : 소스코드 파일들을 컴퓨터에서 실행할 수 있는 소프트웨어로 변환하는 일련의 과정<br>
>즉, 컴파일은 빌드의 부분 집합입니다.
## 2. 의존성 관리툴을 배우는 이유.

지금부터 여러분들은 지금 스위프트 언어로 iOS 단말기에서 사용가능한 실시간 네비게이션 서비스를 오픈소스로 개발하고 있다고 가정해봅시다.
<br><br>
여러분들은 지금 밑천이 없기 때문에 다른 오픈소스 프로젝트를 먼저 찾아 다니게 될 것입니다. 그래고 3주 동안 오픈소스 프로젝트를 뒤적인 결과 위성 API, 최단 경로 API, 음성 API, 그래픽 API를 찾아냈습니다.<br><br>
그리고, 여러분들은 약 6개월간의 해당 API를 이용하여 네비게이션 애플리케이션을 완성했습니다. 애플리케이션을 완성한 기쁨에 겨워 눈물이 날 지경입니다.<br><br>
그런데, 여러분들이 이 네비게이션 애플리케이션을 오픈소스로 배포하는데, 굳이 여러분들이 사용했던 위성, 최단 경로, 음성, 그래픽 API들을 프로젝트에 모듈 혹은 소스 형태로 포함을 시켜야할까요? 판단하시는 분들에 따라 다르겠지만, 언뜻 보기엔 모듈을 직접 포함하는 것이 더 낫지 않을까요?<br><br>
모듈이 포함되어 있지 않다면, 아마 여러분들의 네비게이션 애플리케이션 소스를 열어본 사람들은 한결같이 “모듈을 따로 설치해야돼?” 라고 말할 것입니다.<br><br>
하지만 이런 얕은 생각은 금물, 여러분들의 네비게이션이 100% 완벽하다고 확신할 수 있나요? 그렇지 않을 것입니다. 그렇다면 여러분들이 사용한 API도 100% 완벽하다고 확신할 수 있나요? 이건 아마 상황에 따라 다를 수 있겠죠.<br><br>
의존성 관리 도구가 필요한 이유는 바로 여기서 두각을 나타냅니다. 여러분들이 모듈을 직접 포함시키면, 모듈에 버그가 있을 가능성을 배제한 채, 어쩌면 구버전이 되어버린 모듈을 이용하여 배포하는 꼴이 되는 것입니다.<br><br>
의존성 관리 툴은 여러분들이 사용하는 모듈을 일괄 관리 해주는 역할을 합니다.<br><br>
만약 최단 경로 API를 이용하는 도중 획기적으로 빠른 기가막힌 초고속 최단 경로 알고리즘을 적용한 최단 경로 API가 업데이트되어 배포되고 있다는 사실을 모른다면 이걸 누가 알려주나요. 여러분이 과연 주기적으로 검색해서 찾아내기나 할까요?<br><br>
이 경우 최단 경로 API 개발자는 자신의 소스 코드를 새로이 업데이트 하여 원격 저장소에 업로드 할 것입니다. 그리고 여러분들은 그저 원격 관리툴을 이용해 의존성 관리 도구에게 바뀐 것이 있는지 확인을 부탁하면 됩니다.<br><br>
또한 의존성 관리 툴은 여러분이 사용하는 모듈이 의존 중인 모듈까지도 재귀적으로 업데이트 해준다는 장점이 있습니다. 만약 음성 API가 자연어 처리 API와 사운드 API를 사용하고 있는데, 의존성 관리 툴이 자연어 처리 API와 사운드 API만 쏙 빼놓고 음성 API만 불러 온다면 여러분의 코드는 반드시 빌드 실패 에러가 발생하고 말겠죠.<br><br>
## 3. gradle, maven, ant.
### 1. 빌드툴 발전 역사
자바 초반엔, 사용할 수 있는 유일한 빌드 도구가 Make 밖에 없었습니다.<br>
Make는 나중에 GNU Make로 발전되었습니다.<br>
하지만, 우리가 자바를 사용하면서 필요한 기능들은 점점 많아졌고 이에 따라 빌드 도구 또한 점점 진화되었습니다.<br>
<br>
JVM ecosystem은 다음과 같은 3개의 빌드 도구가 핵심이 되었습니다.<br>
1. Apache Ant with Ivy
2. Maven
3. Gradle
### 2. ant with ivy
Ant는 "modern" 의 빌드 도구들 중에 최초. 여러 면에서 Make와 비슷합니다. 2000년도에 시작되었으며 짧은 기간 안에 가장 인기있는 자바 프로젝트의 빌드 도구가 되었습니다. 또한 Ant는 굉장히 쉽게 배울 수 있어서 누구나 특별한 준비과정 없이 시작할 수 있습니다. Ant는 절차지향적인 프로그래밍 아이디어를 기반으로 되어있습니다. 처음 Ant가 시작된 후에 plug-in을 잘 받아들이도록 향상되었습니다.
> plug-in은 웹 브라우저에서, 제 3자가 만든 소프트웨어를 이용하여 웹 브라우저가 표시할 수 없는 각종 형식의 파일을 웹 브라우저의 윈도우 내에 표시되도록 하는 구조.

빌드 스크립트를 작성하기 위한 포멧으로써 메인 Drawback은 XML 이었습니다. XML은 절차 프로그래밍 접근 방식인 Ant의 사용에 적합하지 않았습니다. Ant의 또다른 문제는 XML이 관리하기 힘들 정도로 커지는 추세라는 것이었습니다.<br>
<br>
나중에, 네트워크를 통한 의존성 관리가 필수로 되면서 Ant는 Apache Ivy를 채택했습니다.
Ant의 주요 장점은 빌드 프로세스의 제어입니다.<br><br>
[ivy.xml]
```
<ivy-module version="2.0">
    <info organisation="org.apache" module="java-build-tools"/>
    <dependencies>
        <dependency org="junit" name="junit" rev="4.11"/>
        <dependency org="org.hamcrest" name="hamcrest-all" rev="1.3"/>
    </dependencies>
</ivy-module>
```
[build.xml]
```
<project xmlns:ivy="antlib:org.apache.ivy.ant" name="java-build-tools" default="jar">
 
    <property name="src.dir" value="src"/>
    <property name="build.dir" value="build"/>
    <property name="classes.dir" value="${build.dir}/classes"/>
    <property name="jar.dir" value="${build.dir}/jar"/>
    <property name="lib.dir" value="lib" />
    <path id="lib.path.id">
        <fileset dir="${lib.dir}" />
    </path>
 
    <target name="resolve">
        <ivy:retrieve />
    </target>
 
    <target name="clean">
        <delete dir="${build.dir}"/>
    </target>
 
    <target name="compile" depends="resolve">
        <mkdir dir="${classes.dir}"/>
        <javac srcdir="${src.dir}" destdir="${classes.dir}" classpathref="lib.path.id"/>
    </target>
 
    <target name="jar" depends="compile">
        <mkdir dir="${jar.dir}"/>
        <jar destfile="${jar.dir}/${ant.project.name}.jar" basedir="${classes.dir}"/>
    </target>
 
</project>
```
### 3. maven
Maven은 2004년 출시되었습니다. Maven의 목표는 Ant를 사용하는 개발자들이 마주하게되는 문제들의 일부를 향상시키는 것이었습니다. Build Specification을 작성하기 위한 포멧으로써 Maven은 XML을 계속해서 사용했습니다.
<br><br>
하지만 Ant와 구조는 많이 다릅니다. Ant는 개발자에게 일부 task에 있어서 성공적인 실행을 하기 위해 모든 커맨드를 작성하도록 요구합니다. 반면에 Maven은 규칙에 Convention에 의존하고 이용가능한 타겟들을 제공합니다. 또한 Maven은 네트워크를 통해 Dependency를 다운받을 수 있도록 도입했습니다. Maven은 소프트웨어를 자체적으로 진화시킵니다.<br><br>
그러나, Maven은 문제가있습니다. 같은 라이브러리내에 다른 버전들 사이의 충돌에 대해서 의존성 관리가 잘 되지 않습니다. XML은 굉장히 구조적이고 표준화되어있습니다. 타겟에 대한 사용자 지정이 어렵습니다. Maven은 Dependency Management에 대부분의 초점이 맞춰져 있기 때문에 복잡하고 사용자 지정에 의한 빌드 스크립트들은 Ant보다 Maven에서 더 작성하기 어렵습니다.<br><br>
XML로 쓰여진 Maven 환경설정은 점점 더 커지고 귀찮아졌습니다. 대규모 프로젝트에서 수백개의 코드 라인이 생길 수 있습니다.<br><br>
Maven의 주요 장점은 생명주기 입니다. 프로젝트가 특정 기준에 기반하는 한 Maven을 기반으로 한 프로젝트는 상대적으로 쉽게 생명주기의 구멍을 통과할 수 있습니다.<br><br>
DSLs(Domain Specific Language)의 관심이 증가하고있습니다. 이건 어떤 구체적인 도메인에 속한 문제들을 해결하기 위해 언어들이 설계되도록 하는 것입니다. 여러 빌드의 경우에 있어서 DSL을 적용한 결과중 하나가 Gradle입니다.<br><br>
[pom.xml
```
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
    http://maven.apache.org/maven-v4_0_0.xsd">
 
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.technologyconversations</groupId>
    <artifactId>java-build-tools</artifactId>
    <packaging>jar</packaging>
    <version>1.0</version>
 
    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.11</version>
        </dependency>
        <dependency>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest-all</artifactId>
            <version>1.3</version>
        </dependency>
    </dependencies>
 
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>2.3.2</version>
            </plugin>
        </plugins>
    </build>
 
</project>
```
### 3. graddle
Gradle은 DSL을 기반으로 한 도구들과 그 도구들 가장 위에있는 빌드들의 장점을 합쳤습니다. Gradle은 Ant의 power, Maven의 생명주기를 기반으로 한 유연성 가지고 있으며 사용이 손쉽습니다. 2012년 출시되었습니다.
<br><br>
그리고 짧은 기간에 많은 이목을 끌었습니다. 예를들어 구글은 Gradle을 Android OS를 위한 빌드 도구로 채택했습니다.
<br><br>
Gradle은 XML을 사용하지 않습니다. 그 대신에 Groovy(JVM Language 중 하나)를 기반으로한 DSL을 가지고 있습니다.
<br><br>
그 결과 Gradle Build Script는 Ant, Maven 보다 짧고 깔끔합니다.
<br><br>
DSL은 구체적인 문제들(DSL은 생명주기를 통과하는 소프트웨어를 편집으로부터 정적 분석과 테스팅으로 변환시킴)을 해결하기 위해 설계되었기 때문에 Gradle을 사용하면 코드의 상용구의 양이 엄청 줄어듭니다.
<br><br>
초기에 Gradle은 Apache Ivy를 Dependency Management로 사용했습니다. 하지만 나중에 자신만의 Native dependency resolution engine으로 바꾸었습니다. Gradle effort는 다음과 같이 요약됩니다. "Convention is good and so flexibility"
<br><br>
[ build.gradle ]
```
apply plugin: 'java'
apply plugin: 'checkstyle'
apply plugin: 'findbugs'
apply plugin: 'pmd'
 
version = '1.0'
 
repositories {
    mavenCentral()
}
 
dependencies {
    testCompile group: 'junit', name: 'junit', version: '4.11'
    testCompile group: 'org.hamcrest', name: 'hamcrest-all', version: '1.3'
}
```
http://jjaekjjaek.tistory.com/entry/Gradle-%EA%B0%80%EC%9D%B4%EB%93%9C%EB%9D%BC%EC%9D%B8#_Toc380586548
## 4. Servlet - WAS 구동과정 및 Servlet 생명주기. 그리고 JSP.
http://woony5231.tistory.com/entry/Servlet-WAS-%EA%B5%AC%EB%8F%99%EA%B3%BC%EC%A0%95-%EB%B0%8F-Servlet%EC%9D%98-%EC%83%9D%EB%AA%85-%EC%A3%BC%EA%B8%B0 참고 (Servlet - WAS 구동과정)

http://anster.tistory.com/128 참고 (JSP 등장과 처리 과정)

http://ultrasound.tistory.com/entry/JSP%EB%8F%99%EC%9E%91%EC%9B%90%EB%A6%AC   //JSP 동작원리

## 5. web server 및 어플리케이션의 이해와 tomcat 구조

http://sungbine.github.io/tech/post/2015/02/15/tomcat%EA%B3%BC%20apache%EC%9D%98%20%EC%97%B0%EB%8F%99.html Web Server와 WAS(Web Applicatio Server)의 차이점. 

http://jang8584.tistory.com/72 //톰켓의 세부적인 구조.

## 6. 실제 Servelet 프로젝트 구조 및 간단한 실행

http://androphil.tistory.com/entry/%EC%9D%B4%ED%81%B4%EB%A6%BD%EC%8A%A4-%ED%8C%81-Dynamic-Web-Project-%EC%83%9D%EC%84%B1-%ED%9B%84-servlet-%EC%8B%A4%ED%96%89-Hello-World-%EC%B0%8D%EA%B8%B0

## 7. Java Beans에 대하여

http://noritersand.tistory.com/164