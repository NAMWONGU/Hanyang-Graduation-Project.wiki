### 1. 리퀘스트 매핑이 되기위한 매핑과 그 매핑을 처리하는 핸들러 등록과정
좀전의 컨텍스트의 refresh()메소드가 호출될 때 다음과 같이 해당 핸들러가 등록이 된다.
이때 DispatcherServlet의 onRefresh()리스너에서 핸들러가 등록되는데 여기서 등록되는 이유는 해당 리퀘스트 매핑에서 리퀘스트 요청이 서블릿 컨테이너에서 스프링 컨테이너로 전달 되고 난 후, 스프링 컨테이너에서 처리하는데 이때 처리하는 곳이 DispatcherServlet 클래스이기 때문이다.
```
<wac.refresh()>

ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory(); //컴포넌트 스캔
...
finishRefresh(); //여기에서 리퀘스트 매핑이 init된다.

//이때 DispatcherServlet에 등록한 리스너인 onRefresh()에서 해당 리퀘스트매핑이 등록된다.


@Override
void onRefresh(ApplicationContext context) {
	initStrategies(context);
}
```
그리고 여기서 여러 과정을 거쳐서 
```
public Object applyBeanPostProcessorsBeforeInitialization
                                                (Object existingBean, String beanName) {
        ...
        result = beanProcessor.postProcessBeforeInitialization(result, beanName);
//org.springframework.web.servlet.mvc.annotation.DefaultAnnotationHandlerMapping빈 실행
//컴포넌트 스캔을 진행할 때 기본적으로 위의 빈을 추가해준다. 
//그리고 이 빈을 실행해줄때, 컴포넌트스캔에서 등록된 @Controller가 실행이 된다.
        ...
}
```

```
protected void detectHandlers() throws BeansException {
...
	String[] beanNames = (this.detectHandlersInAncestorContexts ?
	    BeanFactoryUtils.beanNamesForTypeIncludingAncestors
            (getApplicationContext(), Object.class) :
	    getApplicationContext().getBeanNamesForType(Object.class));

	for (String beanName : beanNames) {
		String[] urls = determineUrlsForHandler(beanName);  
                //해당 @Controller어노테이션이 붙은 클래스에서 RequestMapping을 찾아서 
                그 url을 찾아주고 url과 그에 따른 Handler를 등록해준다.
		if (!ObjectUtils.isEmpty(urls)) {
			registerHandler(urls, beanName);
//이때 해당 컨트롤러 클래스 객체를 생성해주고 url과 매핑해준다. 
//그리고 해당 리퀘스트 매핑을 메소드를 실행할 때, 이 객체를 이용한다.
//이 객체를 이용한다는 말은, java reflection에서 Method객체가 
//추후에 invoke를 하기 위해서 필요한 instance가 여기서 생성해준 객체가 된다.
		} else {
                ...
	}
}


ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ
determineUrlsForHandler(beanName) 여기에서 
...
RequestMapping mapping = context.findAnnotationOnBean(beanName, RequestMapping.class);
붙은 어노테이션을 찾아서 모든 url들을 다 찾아준다.
...
```

### 2. 리퀘스트 매핑이 호출되는 과정.
만약 사용자가 다음과 같이 http://localhost:8080/testmvc/ 이런식의 Get Request를 서버로 요청했을 때,
Servlet Container가 전달받은 리퀘스트를 Spring Container로 전달해준다. 
즉, Servlet 의 doGet메소드가 호출됨.
```
DispatcherServlet
doGet : Tomcat에서 해당 Servlet페이지를 인식하여 해당 method를 호출해준다.
-> processRequest : 로그라든지 스프링 컨테이너에 사용할 
                     스레드에 현재 리퀘스트에 담긴 정보를 
                      생성해주든지 필요한 각종 Data 생성
-> doService(request, response) : 현재 리퀘스트에 현재 스프링컨테이너에서 
                                  doDispatch를 하기 위해 필요한 Data 생성
-> doDispatch(request, response) : 여기서 해당 리퀘스트를 실행함.
...
mappedHandler = getHandler(processedRequest, false);
//좀전에 1에서의 핸들러를 다른 정보와 함께 Wrapping된 핸들러를 호출.
...
HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());
//1에서 저장된 핸들러에 맞는 어뎁터 호출.
...
mv = ha.handle(processedRequest, response, mappedHandler.getHandler());
// 해당 어뎁터를 통해 핸들러 실행. 
// 여기서 실행된다.
```
이후 몇단계를 걸쳐서 좀전에 url에 따라서 매핑해놨던 핸들러 instance를 통해서
메소드를 만들어낸다.
```
protected ModelAndView invokeHandlerMethod
(HttpServletRequest request, HttpServletResponse response, Object handler)
			throws Exception {
...
ServletHandlerMethodResolver methodResolver = getMethodResolver(handler);
//전달해준 handler 객체를 통해서 해당 handler에 있는 @RequestMapping이 
//붙은 메소드들을 만들어 낼 Method 생성기를 가져온다.
Method handlerMethod = methodResolver.resolveHandlerMethod(request);
//여기서 해당 request의 url을 가져와서 매핑된 Method를 만든다.
...
Object result = methodInvoker.
       invokeHandlerMethod(handlerMethod, handler, webRequest, implicitModel);
//Method실행기를 통하여 해당 Method를 실행한다.
...
}
```
최종적으로 내가 @ReauestMapping어노테이션을 붙인 메소드가 실행된다.
```
public final Object invokeHandlerMethod(Method handlerMethod, Object handler,
			NativeWebRequest webRequest, ExtendedModelMap implicitModel)
...
handlerMethodToInvoke.invoke(handler, args)
...
}
```