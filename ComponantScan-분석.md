## 1. 스프링 Framework ComponantScan
### 1. @Componant가 붙은 클래스들은 ComponentScan의 대상이 되며 해당 클래스를 빈으로 등록시키고 이를 프레임워크에서 concurrent하게 관리합니다.
![](https://raw.githubusercontent.com/NAMWONGU/Hanyang-Graduation-Project/master/image/a7.png)
### 2. 해당 빈들은 @autowired를 통하여 자동으로 객체를 생성해주어 의존성을 주입해줍니다. 이 @autowired를 적용하기 위해서는 ComponentScan의 대상이 되어야 합니다.
![](https://raw.githubusercontent.com/NAMWONGU/Hanyang-Graduation-Project/master/image/a8.png)
### 3. @Controller가 붙은 클래스 역시 ComponentScan의 대상이 되며 해당 클래스를 빈으로 등록시키고 이후 해당 빈에 들어있는 @RequestMapping 이 붙어있는 메소드들을 처리해줍니다.
## 2. 서블릿 컨테이너에서 스프링 컨테이너로 넘어가서 init이 되는 구조.
기존 리퀘스트를 받는 방법은 서블릿이 리퀘스트를 받는 방법과 동일하다. 그러나 스프링 Framework는 서블릿 컨테이너에서 스프링 컨테이너로 리퀘스트를 넘겨주면서부터, 즉 web.xml에서 부터 Spring 프레임워크로 분기된다.
### 0. 분석에 사용한 Spring mvc module을 사용한 sample 예제
![](https://raw.githubusercontent.com/NAMWONGU/Hanyang-Graduation-Project/master/image/a9.png)
### 1. web.xml
```
<servlet>
	<servlet-name>appServlet</servlet-name>
	<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class> //해당 서블릿이 실행이 됨.
	<init-param> //여기서 부터 인제 스프링 컨테이너로 넘어가게 됨을 의미함.
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/spring/appServlet/servlet-context.xml</param-value> 
	</init-param> //여기서 servlet-context에 있는 형식을 파싱해서 서블릿 init을 할때 일부를 실행해줌. 
	<load-on-startup>1</load-on-startup>
</servlet>
```
여기서 DispatcherServlet으로 넘어가게 되고 다음 param-name을 전달해주게 된다.
### 2. DispatcherServlet.class
```
<상속 구조>
HttpServletBean extends HttpServlet
FrameworkServlet extends HttpServletBean
DispatcherServlet extends FrameworkServlet
```
*HttpServletBean* - 여기서 servlet 생명주기가 시작되며 init 메소드에서 initServletBean()가 실행되고 거기에서 ComponantScan이 시작이 됨.<br>
*FrameworkServlet* - 여기서 doPost, doGet등 각종 서블릿 오버라이드 메소드가 정의되고 여기세어 doService를 실행시킴. <br>
*DispatcherServlet* - 여기서 doService가 정의됨. 매핑된 리퀘스트들이 호출이 됨.<br>
### 3. servlet-context.xml
```
...
<context:component-scan base-package="com.naver.testmvc" />
...
```
여기서 base-package에 안에 있는 클래스들을 대상으로 componant-scan이 일어난다.

## 3. ComponantScan.


### 1. 호출순서.
```
HttpServletBean : init() -> 
FrameworkServlet : initServletBean() ->
createWebApplicationContext(WebApplicationContext parent) ->
createWebApplicationContext(ApplicationContext parent) ->
configureAndRefreshWebApplicationContext(wac) ->
wac.refresh()
호출.
AbstractApplicationContext : refresh() ->
obtainFreshBeanFactory(); //Componant Scan 진행
...
invokeBeanFactoryPostProcessors(beanFactory) //Scan을 통해 등록된 빈들이 실제로 처리가 됨.
```


### 2. 주요 클래스 상속구조.
여기서 해당 컨텍스트의 계층구조를 살피고 가면<br>
```
AbstractApplicationContext impl ConfigurableApplicationContext, ...
ㄴAbstractRefreshableApplicationContext
   ㄴAbstractRefreshableConfigApplicationContext
      ㄴAbstractRefreshableWebApplicationContext impl ConfigurableWebApplicationContext
         ㄴXmlWebApplicationContext으로 된다.
```
이 컨텍스트에서 ComponantScan을 한 빈들을 저장하고, 그리고 해당 Context는 DispatcherServlet이 보관한다.


### 3. 주요 함수 설명.


#### 1. HttpServletBean : init()
Servlet 생명주기의 init()함수에서 부터 시작함.
```
...
initServletBean() //호출
...
```


#### 2. FrameworkServlet : @overriding initServletBean()
현재 지금 예제에서는 context가 null이어서 여기서 context 생성. 
(web.xml에서 별도의 WebApllicationContext를 안만들었다.)
```
...
wac = createWebApplicationContext(rootContext); //실행
//rootContext는 web.xml에서 정의한 WEB-INF/spring/root-context.xml에 존재하는 해당 콘텍스트로 만들어진다.
...
```

#### 3. createWebApplicationContext(ApplicationContext parent)
```
...
ConfigurableWebApplicationContext wac =
		(ConfigurableWebApplicationContext) BeanUtils.instantiateClass(contextClass);
//contextClass는 XmlWebApplicationContext.class임. 
//wac의 구체클래스는 XmlWebApplicationContext.
		wac.setParent(parent);
		wac.setConfigLocation(getContextConfigLocation());  
//web.xml에서 정의한 init-param에 나오는 /WEB-INF/spring/appServlet/servlet-context.xml 경로 
//여기서 XmlWebApplicationContext를 만든다. 
configureAndRefreshWebApplicationContext(wac); 
//위에서 설정한 컨피그대로 컨텍스트를 만들어주고 컴포넌트 스캔도 진행함.
...
```
#### 4. configureAndRefreshWebApplicationContext(ConfigurableWebApplicationContext wac)
wac.refresh를 호출하여 해당 컨텍스트를 반영하도록 실행.
```
wac.refresh();
```
---------------------
여기서부터 XmlWebApplicationContext로 넘어가게 됨.
#### 5. AbstractApplicationContext : refresh()
```
...
ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();   
//컴포넌트 스캔을 통해서 beanFactory를 만들어줌.
...

```
beanFactory는 DefaultListableBeanFactory 구체 클래스로 빈들을 등록/검색할 수 있는 BeanDefinitionRegistry 인터페이스를 상속.<br>
또한 빈을 싱글톤으로 관리해주는 DefaultSingletonBeanRegistry클래스를 상속받음.<br>
DefaultListableBeanFactory 에서는 등록된 빈들은 DefaultListableBeanFactory 클래스의 ConcurrentHashMap타입의 beanDefinitionMap에 저장.
```
private final Map<String, BeanDefinition> beanDefinitionMap 
        = new ConcurrentHashMap<String, BeanDefinition>();
```
#### 6. obtainFreshBeanFactory()
```
protected ConfigurableListableBeanFactory obtainFreshBeanFactory() {
	refreshBeanFactory();//지금 컨텍스트의 beanFactory를 생성해주고 컴포넌트 스캔을 해줌.
	ConfigurableListableBeanFactory beanFactory = getBeanFactory();
	if (logger.isDebugEnabled()) {
		logger.debug("Bean factory for " + getDisplayName() + ": " + beanFactory);
	}
	return beanFactory;
}




------------------------------------------------------------------
AbstractApplicationContext를 상속받은
AbstractRefreshableApplicationContext에서 오버라이딩된 
refreshBeanFactory()에서

try {
	DefaultListableBeanFactory beanFactory = createBeanFactory(); 
       //빈팩토리 생성.
	
        ...

	loadBeanDefinitions(beanFactory); //여기서 ComponantScan 이루어짐.
	synchronized (this.beanFactoryMonitor) {
		this.beanFactory = beanFactory;
                //현재 컨텍스트의 빈팩토리에 생성한 빈팩토리를 등록.
	}
}		
------------------------------------------------------------------




이후 실질적으로 패키지를 스캔을 하는 과정은 다음과 같은 과정을 거쳐서 parse함수에서 진행됨.
loadBeanDefinitions -> ... -> doLoadBeanDefinitions -> ... -> registerBeanDefinitions -> 
documentReader.registerBeanDefinitions(doc, createReaderContext(resource)) -> 
parseBeanDefinitions -> delegate.parseCustomElement -> 
handler.parse -> ... -> parse에서 진행됨.
다큐먼트 리더를 읽어오고 등등 이런 저런 설정들을 거쳐서 parse로 도달한다.
```
#### 7. parse(Element element, ParserContext parserContext)
```
public BeanDefinition parse(Element element, ParserContext parserContext) {
        ...
	// Actually scan for bean definitions and register them.
	ClassPathBeanDefinitionScanner scanner = configureScanner(parserContext, element);
	Set<BeanDefinitionHolder> beanDefinitions = scanner.doScan(basePackages);
        //실질적으로 컴포넌트 스캔이 이루어진다.
	...
}	
```
#### 8. protected Set<BeanDefinitionHolder> doScan(String... basePackages) {
실질적으로 컴포넌트 스캔에서 가장 중요하다.
```
...
Set<BeanDefinitionHolder> beanDefinitions = new LinkedHashSet<BeanDefinitionHolder>();
for (String basePackage : basePackages) {
	Set<BeanDefinition> candidates = findCandidateComponents(basePackage);
        // 특정 패키지에 컴포넌트를 모두 읽어온후, 적절한 것을 찾아서 빈으로 불러온다.
	for (BeanDefinition candidate : candidates) {
        // 리소스를 검사하기 각 리소스를 순회
		...
		if (candidate instanceof AbstractBeanDefinition) {
			postProcessBeanDefinition((AbstractBeanDefinition) candidate, beanName);
                        // 해당 빈의 Autowired가 있는지 검사
		}
		if (candidate instanceof AnnotatedBeanDefinition) {
			AnnotationConfigUtils.
                            processCommonDefinitionAnnotations((AnnotatedBeanDefinition) candidate);
                        // 다른 어노테이션들 검사(@Lazy, @Role 등..)
		}
		if (checkCandidate(beanName, candidate)) {
                // 프레임워크 내부 빈 적합성 검사. 만약 해당 빈 name이 존재하지 않을 경우 무조건 true
			BeanDefinitionHolder definitionHolder = 
                            new BeanDefinitionHolder(candidate, beanName);
			definitionHolder = AnnotationConfigUtils.
                            applyScopedProxyMode(scopeMetadata, definitionHolder, this.registry);
                        // 결국 최종적으로 스캔한 컴포넌트가 적합한 빈이면 빈으로 등록.
			beanDefinitions.add(definitionHolder);
			registerBeanDefinition(definitionHolder, this.registry);
                        // bean registry에 등록
		}
	}						
}
return beanDefinitions;
```
#### 9. Set<BeanDefinition> findCandidateComponents(String basePackage)
doScan함수에서 해당 패키지의 컴포넌트리소스들을 찾은 후, 이들의 리소스를 빈으로 바꾼후, 해당 빈의 적합성을 검사한다.
```
...
Resource[] resources = this.resourcePatternResolver.getResources(packageSearchPath);
//올바른 컴포넌트 리소스들을 가져온다. 이때 본 예제에서는 
//@Controller와 @Componant가 붙은 HomeController와 TestAutoWired의 path를 가져오게 된다.
...
for (Resource resource : resources) { //리소스들 순회
...
if (isCandidateComponent(metadataReader)) { //해당 리소스들이 적합한지를 확인한다.
//이때 적합성여부를 확인하는것은 ComponantScan을 할때 설정으로 준 것에 맞나 안맞나를 확인한다.
ScannedGenericBeanDefinition sbd = new ScannedGenericBeanDefinition(metadataReader);
//빈을 생성하고 해당 리소스를 등록한다. 그리고 해당 빈의 적합성을 확인한다.
...
candidates.add(sbd);//해당 빈이 적합하다면 그것을 등록해주고 나중에 이를 반환한다.
...



------------------------------------------------------------------
boolean isCandidateComponent(MetadataReader metadataReader)
여기서 실제로 
for (TypeFilter tf : this.excludeFilters) {
	if (tf.match(metadataReader, this.metadataReaderFactory)) {
		return false;
	}
}
for (TypeFilter tf : this.includeFilters) {
...
}
해당 프로젝트의 xml에서 설정한 ComponantScan의 include설정과 exclude설정이 적용된다.
------------------------------------------------------------------
```