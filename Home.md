基础
1、byte：8个字节；short：16个字节；int：32个字节；long：64个字节；double：64个字节；folat：32个字节；char：64个字节；
   boolean：32个字节；
2、String类不能被继承；因为String被final关键字修饰过；
3、String：不能被继承，String中的值发生改变时jvm会开辟一个新的内存空间，所以会存在资源的浪费；
   StringBuffer：是属于线程安全的多线程操作字符串
   StringBuilder：是属于非线程安全的单线程操作字符串
4、ArrayList：
     存储的数据是无序的
			 	数据结构是数组，
				实现了RandomAccess接口
				属于非线程安全的，
				初始化大小为10，扩容原内存的1.5倍的内存空间；
	LinkedList：	存储的数据是有序的
				数据结构是链表形式
				未实现RandomAccess接口
				没有初始大小，没有扩容机制
5、	父类静态代码块>子类静态代码块>子类main()方法>父类构造代码块>父类构造方法>子类构造	代码块>子类构造方法
6、	Map：存储键值对，键不允许重复，值可以重复
	HashMap：	非线程安全
				根据键的HashCode值存储数据
				键的数据结构是红黑树
				只允许一条数据的键值为null
				数据是无序的
				不支持线程同步，如需同步可以使用Collections.synchonizedMap(HashMap 				map)
	HashTable：	线程安全
				根据键的HashCode值存储数据
				不允许数据的健或者值为null
	LinkedHashMap：	数据结构是链表和哈希表
					元素有序
					有唯一性
	TreeMap：	非线程安全
				键的数据结构是红黑树，保证了键的唯一型和排序
					自然排序：使用java.lang.Comparable接口中的compareTo(Object obj)方								法实现
					比较器排序：通过new(创建)java.util.Comparator接口中的compare方法实								现
	ConcurrentHashMap：	线程安全
						可在并发下使用
						线程间不需要锁的竞争
						jdk1.5-1.7:
							通过Segment实现了分段锁技术
							分段锁过多会浪费内存资源
							数据结构是由Segment数组结构和HashEntry数组结构组成								Segment数组结构：
								HashEntry数组结构：
						jdk1.8：
							
7、	ConcurrentHashMap：
			放弃分段锁的原因：
				加入多个分段锁浪费内存资源
				生产环境中，map在放入时竞争同一个锁的概率非常低，分段锁会造成更新等操				作的长时间等待
				提高GC的效率
			JDK1.8的同步方案：
				通过synchroninzed进行加锁处理，当第一个对象的内存未满或未停止操作时进				行加锁
			放弃分段锁造成的问题：
				synchronize效率上面不如ReentrantLock(分段锁)
				用时间换空间
			个人设计思路：
				synchronize和ReentrantLock(分段锁)组合使用
8、	有序的Map实现类：
			TreeMap:	
				顺序规则：默认key为生序
				实现方式：基于比较器Comparator
			LinkedHashMap：
				顺序规则：默认数据插入顺序
				实现方式：基于链表
9、	抽象类：	方法声明
			方法实现
			子类继承
			普通变量
			可以有构造函数
			
	接口：	方法不可以有方法体
			修饰符不能为private
			不能有构造函数
	类不可以继承多个类
	接口可以继承多个接口
	类可以实现多个接口
10、	继承：一个类可以继承其他的类，并继承其函数和变量，同时可以新增方法，通过extends实现
	聚会：一个对象和另一个对象时包含关系，群体与个体的关系
11、	BIO：	同步并阻塞
			服务器实现模式：一个连接对应一个线程，客户端游连接请求服务器端就需要启动一						个线程
			适用场景：连接数目较小且固定的架构，并发局限在应用中
			问题：	这样会造成大量的线程创建问题
				 	对服务器资源要求较高
			问题解决方案：通过线程池的机制进行线程复用
	NIO：	同步非阻塞
		 	服务器实现模式：一个请求对应一个线程，客户端返送的连接请求会注册到多路复用						器上，多路复用其轮询到连接有IO请求时才启动新的线程进行处理
			适用场景：连接数目多且短连接的架构，并发局限在应用中
	AIO(NIO2)：	异步非阻塞
			服务器实现模式：一个有效请求一个线程，客户端的IO请求全部由OS先完成在通知服						务器应用启动线程进行处理
			适用场景：连接数目多且长连接的架构，充分调用OS参与并发操作
	Reactor模式：反应器模式，处理一个或多个客户端并发交付服务请求的事件设计模式，请求抵				达时，服务处理程序使用IO多路复用策略，通过同步的方式把请求派发到相关的				请求处理程序
				角色构成：
					Handle(句柄/描述符)：事件产生的发源地
					Synchronous Event Demultiplexer(同步事件分离器)：
								系统调用，等待事件的发生，在调用的时候会被阻塞，直到								同步事件分离器有事件产生为止
					Event Hanler(事件处理器)：事件处理的原始接口，提供了多个回调函数
					Concrete Event Handler(具体事件处理器)：是对事件处理器的具体实现
					Initiation Dispatcher(初始分发器)：就是Reactor角色，规范了事件的调度								方式并提供了用用进行事件处理器的注册、删除等设施。
				流程：	初始化Initiation Dispatcher(初始分发器)将若干个Concrete Event 						Handler(具体事件处理器)注册到Initiation Dispatcher(初始分发器)，						在注册的同时指定感兴趣的事件，
				单线程：
				多线程：
12、	反射原理：程序在运行时动态获取到对象的信息操作
	获取Class对象的方法：
				类名.clas：获取到方法区该类型的类型信息
				getClass()：属于本地方法，且不允许子类重写
				forName()：需要传入全类名，返回方法区代表的Class对象，若加载区没有将优							先进行类加载
	反射创建类实例的方式：
				class：类对象
				Constructor：类的构造器对象
				Field：类的属性对象
				Method：类的方法对象
13、	反射中，Class.forName和ClassLoader区别？
	答：
		Class.forName：调用的是Class.forName(className, true(类是否需要初始化/默认初始化
				(true)),classloader),初始化完成出发目标对象的static代码块，static参数会被再				次初始化
		ClassLoader：调用的是ClassLoader.loadClass(className,false(目标对象是否进行链				接))，不进行链接将进行初始化、静态代码块、静态对象等一系列执行步骤
14、	描述动态代理的几种实现方，分别的优缺点？
	答：
		java动态代理：利用反射机制生成一个实现代理接口的匿名类，在调用方法前调用					InvokeHandler来处理
					优点：生成类比较高效
					缺点：目标类必须基于统一的接口，有一定的局限性
		CgLib动态代理：利用ASM开源包，对代理对象类的class文件进行加载，通过修改字节码生					成子类来处理
					核心类：
							net.sf.cglib.proxy.Enhancer ==>主要的增强类
							net.sf.cglib.proxy.MethodInerceptor ==>主要的方法拦截类，									Callback接口的子接口，需要用户实现
							net.sf.cglib.proxy.MethodProxy ==>JDK的									java.lang.rflect,Method类的代理类，可以通过									methodProxy.invokeSuper(proxy,args);实现对原对									象方法的调用
							net.sf.cglib.proxy.MethodInerceptor ==>接口通用的回调类									型，通过基于代理的AOP实现拦截方法的调用
					实现方式：
						继承：可以通过super调用target方法，Spring不支持
						引用：
					优点：	执行过程比较高效
							应用广泛
					缺点：和底层直接交互
16、CGlib实现接口代理的原理：
17、	final的作用？
	答：	
		修饰类：被修饰的类不能被继承；
		修饰类属性：被修饰的方法不能被重写；
		修饰类方法：被修饰的变量的值不能被修改；
18、单例模式的实现：
	答：
		饿汉模式：
			public class Singleton {  
     				private static Singleton instance = new Singleton();  
     				private Singleton (){}
     				public static Singleton getInstance() {  
     					return instance;  
     				}  
 			}
			运行方式：
					在类加载同时完成初始化
			优点：	
					获取对象速度快
					避免了多线程同步问题
			缺点：	
					类加载较慢
					无法实现懒加载
					反序列化的情况下会重复创建对象
		懒汉模式(线程不安全)：
			public class Singleton{
				private static Singleton singleton;
				private Singleton(){}
				public static Singleton getInstance(){
					if(singleton == null){
						singleton = new Singleton();
					}
					return singleton;
				}
			}
			运行方式：	
					申明一个静态对象，在第一次调用时初始化
					第一次加载同时实例化
			优点：	
					节约资源
			缺点：	
					多线程不能正常使用
					第一次加载时较慢
					反序列化的情况下会重复创建对象
		懒汉模式(线程安全)：
			public class Singleton{
				private static Singleton singleton;
				private Singleton(){}
				public static synchronized Singleton getInstance(){
					if(singleton == null){
						singleton = new Singleton();
					}
					return singleton;
				}
			}
			运行方式：
					申明一个静态对象，在第一次调用时初始化
					第一次加载同时实例化
					每次调用getInstance()都需要进行同步
			优点：	
					支持多线程
			缺点：	
					同步产生的资源开销较大
					反序列化的情况下会重复创建对象
		双重检查模式(DCL)：
			public class Singleton{
				private volatile static Singleton singleton;
				private Singleton(){}
				public static Singleton getInstance(){
					if(singleton == null){
						synchronized (Singleton.class){
							if(singleton == null){
								singleton = new Singleton();
							}
						}
					}
					return singleton;
				}
			}
			运行方式：
					申明一个静态对象，在第一次调用时初始化
					第一次加载同时实例化
					通过volatile实现多重检查模式
			优点：
					线程安全
					资源利用率高
					很大程度解决了多余同步情况
			缺点：
					第一次加载时反应较慢
					反序列化的情况下会重复创建对象
		静态内部类单例模式：
			public class Singleton{
				private Singleton(){}
				public static Singleton getInstance(){
					return Singleton.singleton;
				}
				private static class SingletonHolder{
					private static final Singleton sInstance = new Singleton();
			}
			运行方式：
					首次加载Singleton时不初始化实例
					首次调用getInstance()时JVM加载SingletonHolder并初始化Singleton实例
			优点：
					线程安全
					Singleton唯一性
			缺点：
					反序列化的情况下会重复创建对象
		枚举单例模式：
			public enum Singleton{
				INSTANCE;
				public Singleton getInstance(){
					return INSTANCE;
				}
			}
			编译后代码：
				public final class Singleton extends Enum<Singleton>{
					public static final Singleton SINGLETON;
					public static Singleton[] values();
					public static Singleton valueOf(String s);
					static();
				}
			运行方式：
					对象实例被声明为static
					JVM规定枚举变量的唯一性
			优点：
					线程安全
					确保单例性
					解决了反序列化的情况下会重复创建对象
			缺点：
		使用容器实现单例模式：
			public class Singleton{
				private static Map<String，Object> objMap = new HashMap<String，					Object>();
				private Singleton(){}
				public static void registerService(String key，Object instance){
					if(!objMap.containsKey(key)){
						objMap.put(key，instance);
					}
				}
				public static Object getService(String key){
					return objMap.get(key);
				}
			}
			运行方式：
					使用容器对多种单例类统一管理，根据key获取相应的对象
			优点：
					降低使用成本
					降低了耦合度
			缺点：
		反序列化的情况下会重复创建对象的解决方案：
			添加如下方法：
				private Object readResolve() throws ObjectStreamException{
					return singleton;
				}
19、如何在父类中为子类自动完成所有的hashCode和equals实现？这么做有何优劣？
	在父类中实现子类中所有的HashCode和equals的实现：
20、
				不同包下		相同包下		父子类中	    当前类中
	public：		    是			    是			   是		       是
	private：		    否                  否                 否               是
	protected：        否                   是                 是               是
	default：            否                   否                 是               是
21、深拷贝和浅拷贝的区别？	
	深拷贝：
			添加一个指针并申请一个新的内存，新指针执行新的内存
			释放内存只释放当前指针指向的内存，原始内存不会受影响
	浅拷贝：
			增加了一个指针指向已存在的内存地址
			释放内存时会出现释放同一个内存的情况
22、 数组和链表数据结构描述，各自的时间维度？
	数组：
			元素在内存中是连续存放
			每个元素占用的内存是相同
			可以通过下标查找数组中的元素
			指定位置添加元素需要移动大量的元素，并在内存中空出一个元素的空间
			指定删除元素时需要移动大量的元素进行补位
		适用场景：
			存放需要快速访问的数据
			少量或不操作插入和删除元素的数据
		逻辑结构：
			创建时必固定长度
			新增数据时易出现内存溢出
			删除数据时会造成内存浪费
		存放区域：栈区
		内存存储：栈中分配空间操作便捷、自由度小
		时间复杂度：
				查找元素：下标O(1)
				操作元素：O(n)
	 链表：
			元素在内存中是无序存放
			通过元素中的指针进行关联
			对元素进行新增和删除时只需要修改元素中的指针
		适用场景：
			频繁或大量的新增和删除元素的数据
		逻辑结构：
			动态内存分配
		存放区域：堆区
		内存存储：堆中分配空间申请管理麻烦，自由度大
		时间复杂度：
				查找元素：元素指针/O(n)
				操作元素：O(1)
23、	阐述一下对程序异常的理解？
	答：
		程序异常的理解：
			大类型：
				检查性异常：由于用户错误操作或问题引起的异常，这是程序猿无法预见的					特性：在编写时不能被简单的忽略
					解决方案：通过严谨的逻辑处理或throws来实现
				运行时异常：是有可能被程序开发人员疏漏的异常
					特性：在编译时可能被忽略
					解决方案：通过try、catch、finally代码块和throws、throw等关键字实现
				错误：错误非异常，并已脱离程序开发人员所控制的问题，在代码中易被忽略
					特性：编译时无法检查到
			Throwable：
				Error：又称Java虚拟机运行错误(Virtual MachineError)
						属于程序无法捕获或程序无法处理的错误
					生成/生产者：JVM
					抛出者：JVM
					JVM处理机制：线程终止
					NoClassDefFoundError：类定义错误
					LinkageError：链接错误
					OutOfMemoryError：当JVM不能继续执行操作所需的内存资源时
				Exception：属于程序可能捕获或程序可以处理的异常
					RuntimeException(运行时异常)：JVM运行时可能会遇到的异常
						UnCheckedException(不受检查异常)：
									程序中可以选择捕获处理，也可以不处理
								产生原因：程序逻辑错误引起的
								解决方案：从逻辑层面入手处理
							ArrayIndexOutOfBoundsException：数组下标越界
							NullPointerException：空指针异常
							ArithmeticException：算术异常，异常运算条件下会出现的异常
							MissingResourceException：丢失资源异常
							ClassNotFoundException：找不到类异常
						CheckedExceptio(检查异常)：与程序运行的上下文环境有关，即使程								序设计无误也有可能因使用的问题出现。
					NoRuntimeException(非运行时异常)：
						从程序语法的角度时必须进行处理的异常，不处理程序将无法通过编						译。
						IOException：
						SQLException：
				异常使用指导原则：
					不要将异常处理用于正常的控制流
					可恢复的情况使用受检查异常
					编程错误使用运行时异常
					避免不必要的使用受检查异常，可通过状态检查手段规避异常的发生
					优先使用标准的异常
					每个方法所抛出的异常均要有文档
					保持异常的原子性
					不要在catch中忽略掉捕获到的异常
24、简述类加载器？
	答：
		类加载过程：
			加载：将类的class文件读入到内存中，并创建相应的java.lang.Class对象
				实现：应用程序类加载器(Application ClassLoader)
				自定义实现方案：通过继承ClassLoader基类创建类加载器
			链接：将生产的java.lang.Class对象的二进制数据合并到JRE中
				验证：验证加载进来的类内部结构是否正确，并和其他类协调一致
					作用：防止应用被恶意入侵
					类型：
						文件格式验证：验证是否符合Class文件格式规范，并能否被当前JVM								加载处理
						元数据验证：对字节码描述的信息进行语义分析，半段是否符合Java								的语言语法规范
						字节码验证：最重要的验证环节，分析数据流和控制，确定语义的合								法性以及是否符合逻辑
							验证对象：对元数据验证过的方法体进行验证
						符号引用验证：对符号引用转换为直接引用时，延伸到第三解析阶								段，确定访问类型等涉及到引用的情况，保证引用时不会								出现无法访问的问题
				准备：为类的静态变量分配内存，并设置默认初始值
				解析：将类的二进制数据中的符号引用替换为直接引用
					符号引用：一组符号描述所引用的目标，与内存中的布局无关
					直接引用：指向目标的指针、偏移量或能够直接定位的句柄。与内存中的布						局有关
			初始化：为类的静态变量赋予正确的初始值
				例：private static int num = 10;
					初始化过程：num = 0; num = 10;
		类加载时机：
			创建类的实例：通过new关键字实现
			访问类或接口的静态变量，或对静态变量赋值
			调用累的静态方法
			反射（Class.forName）
			初始化一个类的子类，如初始化的是子类会优先初始化该父类
			JVM启动是表明启动类，即文件名和类名相同的类
		宏变量：final类型的静态变量，JVM编译时值已确定直接赋值，反之通过该类来访问宏变量			进行赋值，会导致该类被重新初始化
		类加载器：
			加载Class步骤：
				检查该Class是否载入缓存区
					未载入缓存区：
						判断加载器是否有父加载器
							有父加载器：请求使用父类加载器载入目标类
								载入成功：返回java.lang.Class的对象
								载入失败：寻找该Class文件
									找到：从文件中载入Class,并返回java.lang.Class的对										象
									未找到：抛出ClassNotFountException异常
					已载入缓存区：返回java.lang.Class的对象
			加载器种类：
				启动类加载器(Bootstrap ClassLoader)：C++实现的，JVM的一部分
				其他类加载器(Other ClassLoader)：Java实现的，独立于JVM,全部继承自抽象								类java.lang.ClassLoader
				JDK自有的类加载器：
					启动类加载器(Bootstrap ClassLoader)：加载Java的核心类，通过原生代							码实现不需要java.lang.ClassLoader
						实现：通过sun.misc.Launcher.getBootstrapClassPath().getUrls();获							取核心类库地址
					扩展类加载器(Extension ClassLoader)：加载JRE的扩展目录
						例：lib/ext、java.ext.dirs系统属性置顶的目录中的JAR包的类
					应用程序类加载器(Application ClassLoader)：负责JVM启动时加载来自							Java命令的-classpath选项、java.class.path系统属性、							CLASSPATH指定的JAR包或类的路径
						实现：ClassLoader.getSystemClassLoader()获取系统类的加载器
						父类加载器：ExtClassLoader
		类加载机制：
			全盘负责：该Class和与其关联的类全部由一个加载器完成载入
			双亲委派：加载器接收到Class加载任务时，优先交由父加载器完成载入，父加载器无					法完成则该加载器自主完成
				自定义类加载器实现：
					继承java.lang.ClassLoader
					重写父类加载器的findClass()
				优势：
					通过加载器层级关系避免类的重复加载情况出现
					防止核心类被修改
			缓存机制：保证所有加载过的Class全部被缓存，程序中用到Class时类加载器会优先					到缓存区寻找，如不存在加载器完成载入，并存入缓存区
25、	自定义的java.lang.String类，是否可以被类加载器加载？为什么？
	答：可以
		依据双亲委派的类加载机制，通过自定义类加载器并组合原有的类加载器或基加载器来实现
26、	简述java.lang.Object对象中的hashCode和equals()的理解?在哪些场景下需要重新实现?
	hashCode：
		重新实现场景：需要改变对象中属性的加载规则时
	equals：
		重新实现场景：需要改变对象中属性的比较规则时
27、JDK1.5引入泛型用来解决哪些问题？
	答：解决向下转型所带来的安全隐患，核心组成由声明类和接口不设置参数/属性的类型
28、a.hashcode()的作用，与a.equals(b)的关系？
	答：
		a.hashcode()作用：获取对象的哈希码
		对象之间关系：
			equals()相等，hashCode()一定相等
			equals()不相等，hashCode()可能相等
			hashCode()不相等，equals()一定不相等
			hashCode()相等，equals()不一定相等
29、2个不相等的对象可能存在相同的hashcode？
	答：有可能
30、HashSet内部工作原理？
	答：
		数据结构：哈希表
		特性：
				通过Set接口的实现，保障值的唯一性
				允许一个值为NULL
				无序
				实现了Searlizable和Cloneable接口
				初始化大小：16
				默认装载因子：0.75
		工作流程：
			初始化：通过new实现，创建哈希和装载因子衡量，元素的数量>装载因子*当前容				量，内部数据结构会重建
		影响性能因素：上调装载因子的值，将导致内存的上限减少(减少了内部重建的次数)，并影				响哈希表中的新增和查询操作
31、 什么是序列化，怎样序列化，为什么序列化，反序列化会有什么问题，怎样解决？
	答：
		序列化：将对象转换为字节序列的过程
			原理：
				写入序列化文件头
				将对象类型写入对象类型标记
				写入对象类的元数据信息
					判断元数据
						为Null
							执行writeNull();
						不为Null：
							执行writeNonProxyDesc();
					流程：
							写入类元信息的标记位bout.writeByte(TC_CLASSDESC);
							写入类名、类的序列号、类的标记、类的字段数量、每个字段							的CodeType、字段名、对象类型的字符串表示等信息
							执行bout.writeByte(TC_ENDBLOCKDATA)写入对象描述块的标							记符号
				写入对象的实力数据：
					判断序列化对象是否自定义了writeObject():
						已自定义：调用器自定义的方法重新写入
						未自定义：调用defaultWriteFields(obj.slotDesc)写入
						流程：
								将对象中基本类型的实例数据，直接写入底层数据流中
								引用类型的实例数据，调用writeObject(objVals[I].
								fields[numPrimFields+I].isUnshared())进行递归写入
			实现：实现Serializable接口
			缺点：不安全
				原因：序列化的对象数据转化二进制，完全可逆
				解决方案：
						序列化Hook化(移位/复位)
						数据进行加密/签名
						使用transient的特性处理
						进行打包/解包代理
			不适用场景：被static和transient
		反序列化：将字节序列恢复为对象的过程
32、java8新特性：
		Lambda表达式(闭包)：
			使用：->
			特征：	
					允许把函数作为方法的参数传入
					可选类型声明：
					可选的参数圆括号：
					可选的大括号：
					可选的返回关键字：
		方法引用；
			使用：::
			构造器引用：Class::new
			静态方法引用：Class::static_method
			特定类的任意对象的方法引用：Class::method
			特定对象的方法引用：instance::method
			方法引用：System.out::println
		函数式接口：
		默认方法：
		Stream:
		Optional类：
		Nashorn.JavaScript引擎：
		新的日期时间API:
		Base64: