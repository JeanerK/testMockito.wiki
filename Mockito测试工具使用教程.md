### 引入maven依赖
        Junit为单元测试框架，Mockito为我们的测试工具。

>         <!-- https://mvnrepository.com/artifact/junit/junit -->
>         <dependency>
>             <groupId>junit</groupId>
>             <artifactId>junit</artifactId>
>             <version>4.12</version>
>             <scope>test</scope>
>         </dependency>
>         <!-- https://mvnrepository.com/artifact/org.mockito/mockito-core -->
>         <dependency>
>             <groupId>org.mockito</groupId>
>             <artifactId>mockito-core</artifactId>
>             <version>2.8.47</version>
>             <scope>test</scope>
>         </dependency>

### 测试准备
**第一步：注入被测试类**

> @InjectMocks
> private ChainFactory chainFactory;/

ChainFactory就是我们需要去测试的类，@InjectMocks是Mockito的一个注解。
**第二步：模拟依赖**

> @Mock
> private IBaseService baseService;
> @Mock
> private RedisTemplate redisTemplate;

BaseService, RedisTemplate是ChainFactory里面的依赖，在spring中，我们注入依赖是通过@Autowired注解。
而在Mockito中，我们通过模拟的方式（@Mock注解）把被测试类的依赖模拟出来。
注意，此时，被测试类和我们模拟出来的对象之间没有任何关系，相当于我们只是创建了这么三个模拟对象（并没有真正的创建，不要误会）
**第三步：初始化被测试类**
在第一步和第二步中，我们模拟了被测试类需要的对象，但这还不够，我们需要把被测试类和它的依赖组装在一起。
这一步是固定的，只要用Mockito进行单元测试都需要初始化被测试类，代码很简单，只需要在@Before下面的方法加上下面的代码：
MockitoAnnotations.initMocks(this);
到此为止，测试准备工作就完成了，接下来就是mockito工具的API使用了。
### 正式测试
### 入门案例
如下是需要被测试的类：

> package com.service;

> import com.baseService.BaseServiceImpl;
> import com.mapper.BaseMapperImpl;
> import com.mapper.IBaseMapper;
> import org.springframework.beans.factory.annotation.Autowired;
> import org.springframework.stereotype.Service;

> import java.util.ArrayList;
> import java.util.List;

> @Service
> public class BookServiceImpl extends BaseServiceImpl implements IBookService {
>     @Autowired
>     private ChainFactory chainFactory;
>     @Autowired
>     private IBaseMapper baseMapper;

>     public List<String> selectBookMyself() {
>         return new ArrayList<String>();
>     }
>     public String getString(){
>         String s = baseMapper.selectBookWithCondition(1, "hello test");
>         if(s.length()>1){
>             return s;
>         }else
>             return "hello";
>     }
>     public String testChainCall(){
>         return chainFactory.getBookService().getString();
>     }
>     /*
>     方法内部新建对象。
>      */
>     public String getStringNothing(){
>         BaseMapperImpl baseMapperTemp = new BaseMapperImpl();
>         if(baseMapperTemp.selectBook()==32||"world".equals(baseMapperTemp.selectBookWithCondition(12,"hello"))){
>             System.out.println("这段代码永远不会被执行");
>         }
>         return baseMapper.selectBookWithCondition(1, "hello test");
>     }
> }

在如上被测试类中，可以看到，它有两个依赖：

>     @Autowired
>     private ChainFactory chainFactory;
>     @Autowired
>     private IBaseMapper baseMapper;

初始化可以把被测试类的依赖全部复制到测试代码中，并进行初始化，即上文提到的三步曲：

> @InjectMocks
> private BookServiceImpl bookService;//第一步
> @Mock
> private ChainFactory chainFactory;//第二步
> @Mock
> private IBaseMapper baseMapper;
> @Before
> public void before() throws Exception {
>     MockitoAnnotations.initMocks(this);//第三步
> }

假设我们现在需要测试的是getString()这个方法：

>    public String getString(){
>         String s = baseMapper.selectBookWithCondition(1, "hello test");
>         if(s.length()>1){
>             return s;
>         }else
>             return "hello";
>     }

可以看到，方法的返回值跟baseMapper.selectBookWithCondition(1, "hello test");
这句代码的执行结果有关，但是这句代码不是我们的关注点，我们默认这句代码的执行结果是正确的，不会出错。
但是我们要控制这句代码的返回值，使它的返回值是我们可以控制的，以使其能够满足/不满足紧随其后的判断条件if(s.length()>1)，我们需要编写测试代码使得代码的每一个分支都可以被覆盖，保证if分支代码和else分支都可以被执行一遍，具体请搜索“单元测试覆盖率”。
这就是Mockito等单元测试工具的工作内容。
那么怎么控制这句代码的返回值呢？
请看如下绿色代码（这就是对上面绿色代码的单元测试用例）：

> @Test
> public void testGetString() throws Exception {
>     when(baseMapper.selectBookWithCondition(1, "hello test")).thenReturn("");
>     String s = bookService.getString();
>     Assert.assertEquals(5,s.length());

>     when(baseMapper.selectBookWithCondition(1, "hello test")).thenReturn("helloWorld!");
>     String s1 = bookService.getString();
>     Assert.assertEquals(11,s1.length());
> }

在如上绿色代码中，when()是mockito的接口，它接收这样的参数mock.method()。
在本例中，mock指的是@Mock注解的依赖，如上面代码中的baseMapper；
method指的是我们需要控制返回值的方法，在本例中指selectBookWithCondition()这个方法。
ThenReturn()接口里面的参数就是method的返回值，即当method执行的时候就会返回的值。

>     when(baseMapper.selectBookWithCondition(1, "hello test")).thenReturn("helloWorld!");

如上面代码中当baseMapper.selectBookWithCondition(1,“hello”)执行的时候，就会返回“helloWorld！”这个字符串。
标红的Assert是断言工具，它的作用就是断言两个数据是不是相等，一个对象是否为空等数据断言。
举个例子：

>     Assert.assertEquals(11,s1.length());

AssertEquals()接收了两个参数，11，s1.length()，并且断言两个数据相等。
如果s1的字符串长度为11，那么断言正确，如果s1的字符串长度不是11，那么断言错误；
这里的11就是我们期望我们的程序“正确执行”返回的字符串长度，s1就是程序实际执行返回的字符串。
通过断言就是确定我们的程序是否已经被“正确执行”。具体使用请根据实际情况进行断言，例如：Assert.assertNotNull(s1)等。
### 进阶案例
在单元测试的过程中，我们一定会遇到以下几种情况。
一个方法被多次调用、链式调用
代码：

> package com.service;

> import com.baseService.IBaseService;
> import org.springframework.beans.factory.annotation.Autowired;
> import org.springframework.data.redis.core.RedisTemplate;

> import java.util.Map;

> public class ChainFactory {
>     @Autowired
>     private RedisTemplate redisTemplate;
>     @Autowired
>     private IBaseService baseService; 

>     public String chainCall() {
>         Object t = new Object();
>         String strHello = (String)redisTemplate.opsForHash().get(t,"hello");
>         String sWorld = (String) redisTemplate.opsForHash().get(t,"world");

>         int strLength = 0;
>         if(“hello”.equals(strHello)){
>             strLength = strHello.length();
>             return strHello+strLength;
>         }else{
>             strLength = sWorld.length();
>             return sWorld+strLength;
>         }
>     }
> }

在上面代码中存在两种相对复杂的情况：
绿色代码中存在链式调用和多次调用两种情况，以下说明两种情况的处理方式。
链式调用：
处理链式调用的方式很简单，将每一次调用的返回值都模拟出来。

>      String strHello = (String)redisTemplate.opsForHash().get(t,"hello");

在这段代码中：存在的链式调用为redisTemplate.opsForHash().get(t,"hello")
我们可以把redisTemplate.opsForHash()的返回值模拟出来，因为redisTemplate.opsForHash()的返回值为：HashOprations对象
所以模拟测试代码如下

> @Mock
> private HashOperations hashOperations;

测试代码如下：

>     @Test
>     public void testChainCallHello() throws Exception {
>         when(redisTemplate.opsForHash()).thenReturn(hashOperations);
>         when(hashOperations.get(any(), eq("hello"))).thenReturn("hello");
>         String s = chainFactory.chainCall();
>         Assert.assertNotEquals(s,"hello world");
>     }

聪明的朋友可能看出来了，划了绿色的，重点，要考。
在源代码中

>     Object t = new Object();
>     String strHello = (String)redisTemplate.opsForHash().get(t,"hello");
>     String sWorld = (String) redisTemplate.opsForHash().get(t,"world");

Get方法有两个参数（Object t,Object h）;
在本例中，我们不关注第一个参数的值，也关注不了，这种时候就到了any()接口大展拳脚之时。
在入门案例中我们模拟返回值是用如下形式：

>     when(baseMapper
>     .selectBookWithCondition(1,"hellotest"))
>     .thenReturn("helloWorld!");

请注意标红参数部分，我们给了真实参数，而在测试过程中，有的参数是我们无法给出实际参数的，比如对象引用。
但我们不知道的参数可以用any()去替代（不管有没有实际参数都可以用any()去替代；
但是本例中，get()这个方法执行了两次，所以要用不同的参数去控制两次的返回是不同，也可以通过调用顺序返回不同的值，见demo）。
在上面测试代码绿色部分可以看到：确定的参数不能直接传入，而是要通过用eq()这个接口处理才能直接传入。

>     when(mock.method(any(),eq(realParameter))).thenReturn(something);
>     when(hashOperations.get(any(),eq("hello"))).thenReturn("hello");

如果所有的参数都是确定的也可以不用eq():

>     when(hashOperations.get("hello", "hello")).thenReturn("hello");

也就是说，只有真实参数和any（）匹配器同时使用的时候才需要使用eq()函数。
 
以下是完整测试代码：

>     @Test
>     public void testChainCallHello() throws Exception {
>         when(redisTemplate.opsForHash()).thenReturn(hashOperations);
>         //匹配参数进行同一个方法根据参数不同返回不同的值
>         when(hashOperations.get(any(), eq("hello"))).thenReturn("hello");
>         when(hashOperations.get(any(), eq("world"))).thenReturn("world");
>         String s = chainFactory.chainCall();
>         Assert.assertNotEquals(s,"hello world");
>     }

> @Test
> public void testChainCallHelloWorldSeq() throws Exception {
>     when(redisTemplate.opsForHash()).thenReturn(hashOperations);
>     //根据一次执行过程中方法出现的顺序返回不同的值
>     when(hashOperations.get(any(), any())).thenReturn("hello").thenReturn("world");
>     String s = chainFactory.chainCall();
>     Assert.assertNotEquals(s,"hello world");
> }
 
父类依赖空指针异常
Hand Application Platform（HAP框架）中可以会遇到下面这种情况：
被测试类中有这样一行代码：

> @Override
> @Transactional
> public void deleteByfirmwareId(DvmSkuFirmwareDTO dvmSkuFirmwareDTO) {
>     this.deleteByPrimaryKey(dvmSkuFirmwareDTO);
>     dvmSkuFirmwarMapper.deleteByfirmwareId(dvmSkuFirmwareDTO.getFirmwareId());
> }

当执行到绿色代码部分的单个会报空指针异常，这种情况是父类的依赖没有被模拟
假如父类deleteByfirmwareId（）部分代码如下：

> @Autowired
> protected Mapper<T> mapper;
> @Autowired
> private ServiceListenerChainFactory chainFactory;

> public int deleteByPrimaryKey(T record) {
>     record = this.chainFactory.getChain(this).beforeDelete((IRequest)null, record);
>     int ret = this.mapper.deleteByPrimaryKey(record);
>     this.checkOvn(ret, record);
>     record = this.chainFactory.getChain(this).afterDelete((IRequest)null, record);
>     return ret;
> }

我们只需要在测试类将这些父类的依赖模拟出来，并控制返回值就可以解决这个问题。

代码：

> when(chainFactory.getChain(any())).thenReturn(serviceListenerChain);
> when(serviceListenerChain.beforeUpdate(any(),any())).thenReturn(null);
> when(serviceListenerChain.afterUpdate(any(),any())).thenReturn(null);
> when(serviceListenerChain.beforeInsert(any(),any())).thenReturn(null);
> when(serviceListenerChain.afterInsert(any(),any())).thenReturn(null);

在某些情况下，父类的某些依赖无法模拟时，可以通过反射的方式set
假设dvmSkuService是我们的测试类，skuMapper是我们模拟的一个dvmSkuService的父类的一个依赖，mapper是dvmSkuService父类的依赖属性名。

> Field[] fields = dvmSkuService.getClass().getSuperclass().getDeclaredFields();
> for(Field f : fields){
>     if("mapper".equals(f.getName())){
>         f.setAccessible(true);
>         f.set(dvmSkuService,skuMapper);
>     }
> }

Junit+IDEA+Mockito配合使用的tips
测试类和被测试类之间跳转的快捷键：
Ctrl+Shift+T
创建mock对象不能对final，Anonymous ，primitive，static类进行mock。
参考blog: http://blog.csdn.net/zhangxin09/article/details/42418441
Void类型代码模拟：doNothing().when(mock).method();

 