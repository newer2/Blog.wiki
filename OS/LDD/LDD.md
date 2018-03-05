## 设备驱动基本框架
- 源文件
头文件+模块参数+模块功能函数+其他+模块加载函数+模块卸载函数+模块许可声明
```C
#include <linux/init.h>
#include <linux/module.h>
#include <linux/>
#include "add_sub.h"

static long a=1;	//模块参数
static int b=1;

long add_integer(int a, int b)	//模块功能函数
{

	return a+b;
}
long sub_integer(int a, int b)
{

	return a-b;
}

static int hello_init(void)		//模块加载函数，insmod时自动调用
{
	printk(KERN_ALERT "Hello World\n");
	return 0;
}
static void hello_exit(void)	//模块卸载函数，rmmod时自动调用
{
	printk("KERN_ALTER "Hello World Exit\n");
}

module_param(a, long, S_IRUGO);	//module_param(参数名, 参数数据类型, 参数读写权限)
module_param(b, int, S_IRUGO);	//导出参数没有浮点类型，内核并不能完美的支持浮点类
								//型，printk()也不支持浮点类型

/*+++++导出功能函数以供其他模块调用+++++*/
/*----------
1. 在insmod module.1时，内核发现以ELF格式组织的module.1的.symtab数据结构中有函数可以导出，内核便将其中导出的功能函数的内存地址记录在“内核符号表”；insmd module.2时，在以ELF格式组织的module.2的symtab中发现未解析的函数引用，通过查询“内核符号表”，将对应函数地址写入module.2的symtab中
2. 模块中定义的函数和内核中的函数冲突，怎么办？编译器认为模块中的函数都是私有的，除非使用导出宏
+++++++++++*/
EXPORT_SYMBOL(add_integer);	//导出宏
EXPORT_SYMBOL(sub_integer);

module_init(hello_init);	//模块加载函数和卸载函数的宏定义
module_exit(hello_exit);
MODULE_LICENSE("Dual BSD/GPL");		//模块许可声明
``` 

- Makefile
正确编译内核模块条件：
1. 不同版本的内核需要对应版本的编译工具(eg.gcc binutil)
2. 编译的内核模块应该和测试系统对应同一内核源码
3. 内核源码应该至少编译过一次

```
ifeq ($(KERNELRELEASE),)	# 检查变量KERNELRELEASE是否为空
	KERNELDIR ?= /linux-2.6.34.14/linux-2.6.34.14 
	PWD := $(shell pwd)
modules:	# Makefile的一个功能选项
	$(MAKE) -C $(KERNELDIR) M=$(PWD) modules 	# -C $(KERNELDIR)使编译器进入内核源码目录，读取其Makefile，变量KERNELRELEASE将在这里被赋值(跟踪的makefile文件可知，类似于KERNELRELEASE的许多变量，KERNELVERSION..等等将在这里被赋值并导出)
												# 编译器根据M=$(PWD)第二次进入模块所在目录，并再一次执行Makefile，此时KERNELRELEASE将是内核发布版本信息，
modules_install:
	$(MAKE) -C $(KERNELDIR) M=$(PWD) modules_install
clean:
	rm -rf *.o *~ core .depend .*.cmd *.ko *.mod.c .tmp_versions # 删除中间文件
else
	obj-m := hello.o 	# 开始编译模块
endif
```

- 模块操作
1. insmod 模块.ko 参数1=value1 参数2=value2 #加载模块，加载后自动调用hello_init
2. rmmod 模块.ko #卸载模块，自动调用hello_exit
3. modprobe 可以解决模块之间依赖性的加载和删除模块命令
4. lsmod 列出已经加载模块相关信息
5. modinfo 查询模块作者、版权等信息

### 模块间通信实例
[实例](httpa://github.com/newer2/Blog/wiki/模块间通信实例)

---
## 字符设备驱动分析
--- Questions ---
class_create、device_create等和字符设备创建相关函数
+++++++

--- To Do ---
字符驱动和文件系统提供接口数据结构(inode fp)的关系；
字符驱动和sysfs udev文件系统的关系；
sysfs udev原理简析
+++++++

## 设备驱动模型
*设备驱动模型(DDM)完成任务：*
. 电源管理和系统关机
	设备驱动模型使得电源管理系统能够以正确的顺序遍历系统硬件。例如一个USB宿主适配器，在处理完所有与其连接的设备之前是不能关闭的，这就要求系统提供一个USB宿主适配器之下所连接设备的视图。
. 与用户空间通信
	sysfs虚拟文件系统和设备驱动模型密切相关，通过其，向用户空间提供内核信息。
. 热插拔设备
	设备驱动模型自动捕捉插拔信号，加载驱动程序。
### 核心数据结构
	kobject kset subsystem使设备驱动模型组成一个层次结构。该层次结构将驱动、设备和总线联系起来。
	正因为内核中设备驱动模型合理管理系统中各种各样的驱动，使得驱动工程师并不需要了解设备驱动模型细节就可进行驱动开发。

#kobject相关数据结构#
	最初作为设备对象仅仅提供一个引用计数，随着系统功能增加，其任务也越来越多。提供基本的设备对象管理功能，内核中注册的每一个kobject对应sysfs中的一个目录。
```C
struct kobject {
	const char		*name;
	struct list_head	entry;
	struct kobject		*parent;
	struct kset		*kset;
	struct kobj_type	*ktype;
	struct sysfs_dirent	*sd;
	struct kref		kref;
	unsigned int state_initialized:1;
	unsigned int state_in_sysfs:1;
	unsigned int state_add_uevent_sent:1;
	unsigned int state_remove_uevent_sent:1;
	unsigned int uevent_suppress:1;
};
```
. name：对应于sysfs中的目录名
. entry：连接下一个kobject结构，形成以kset设备对象中list开始的环形链表
. parent：指向其父kobject，形成层次结构，如果存在的话
. kset：指向kset集合
. ktype：指向kobj类型描述符 
. sd：对应sysfs的文件目录
. kref：引用计数，由kobject_get增加引用计数和kobject_put减小引用计数，为零时释放相关设备资源
. state_initialized：kobj是否初始化
. state_in_sysfs：是否已加入sysfs

```C
struct kobj_type {
	void (*release)(struct kobject *kobj);
	const struct sysfs_ops *sysfs_ops;
	struct attribute **default_attrs;
	const struct kobj_ns_type_operations *(*child_ns_type)(struct kobject *kobj);
	const void *(*namespace)(struct kobject *kobj);
};
```
. release：当kobject引用计数为0时，调用过程：kref_put--->kobject_release--->release
. sysfs_ops：对属性的操作函数，读、写操作，对于sysfs中普通属性文件的读写都是通过kobject->ktype->sysfs_ops完成
. 设备对象的属性，可能不止一个属性，每个属性对应一个文本文件，放在kobject对应目录下

```C
struct sysfs_ops {
	ssize_t	(*show)(struct kobject *, struct attribute *,char *);
	ssize_t	(*store)(struct kobject *,struct attribute *,const char *, size_t);
};
```
. 属性读写函数

```C
struct attribute {
	const char		*name;
	mode_t			mode;
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lock_class_key	*key;
	struct lock_class_key	skey;
#endif
};
```
. name：属性名即属性文件名
. mode：属性读写权限，即sysfs中文件读写权限,eg.S_IRUGO S_IWUGO

#kset#
```C
struct kset {
	struct list_head list;
	spinlock_t list_lock;
	struct kobject kobj;
	const struct kset_uevent_ops *uevent_ops;
};
```
. list：属于该kset的所有kobject对象被list_head结构组织成以list开头的双向循环链表
. list_lock：从list中添加、删除kobject的自旋锁
. kobj：内嵌kobject对象，同样对应sysfs中一个目录。所有属于该kset的kobjetc对象的parent指针指向这个内嵌的kobject，kset的引用计数即内嵌的kobjetc对象的引用计数
. uevent_ops：支持热拔插的函数集

```C
struct kset_uevent_ops {
	int (* const filter)(struct kset *kset, struct kobject *kobj);
	const char *(* const name)(struct kset *kset, struct kobject *kobj);
	int (* const uevent)(struct kset *kset, struct kobject *kobj,
		      struct kobj_uevent_env *env);
};
```
. filter：过滤函数，决定热插拔事件发生时，内核是否向用户空间发送事件产生信号
. name：该函数在用户空间的热插拔程序需要知道子系统名字时被调用
. uevent：热插拔程序执行前项环境变量中写入值，因为任何热插拔程序需要的信息可以通过环境变量来传递(热插拔程序属于用户空间，当设备插入、拔掉时产生热插拔事件，这时候内核中会有设备的注册或者删除，同时必然也对应这sysfs中相应设备对象目录的改变。信号向用户空间发送后将会执行热插拔程序，udev设备文件系统通过sysfs，完成设备的自动注册或注销)

### 相关函数操作
#kobject初始化#
```C
/*
 * This function will properly initialize a kobject such that it can then
 * be passed to the kobject_add() call.
 *
 * After this function is called, the kobject MUST be cleaned up by a call
 * to kobject_put(), not by a call to kfree directly to ensure that all of
 * the memory is cleaned up properly.
 */
void kobject_init(struct kobject *kobj, struct kobj_type *ktype)
{
	char *err_str;

	if (!kobj) {
		err_str = "invalid kobject pointer!";
		goto error;
	}
	if (!ktype) {
		err_str = "must have a ktype to be initialized properly!\n";
		goto error;
	}
	if (kobj->state_initialized) {
		/* do not error out as sometimes we can recover */
		printk(KERN_ERR "kobject (%p): tried to init an initialized "
		       "object, something is seriously wrong.\n", kobj);
		dump_stack();
	}

	kobject_init_internal(kobj);	/*初始化kobject内部成员变量*/
	kobj->ktype = ktype;		/*weikobject绑定一个ktype属性*/
	return;

error:
	printk(KERN_ERR "kobject (%p): %s\n", kobj, err_str);
	dump_stack();
}
```
```C
static void kobject_init_internal(struct kobject *kobj)
{
	if (!kobj)
		return;
	kref_init(&kobj->kref);
	INIT_LIST_HEAD(&kobj->entry);
	kobj->state_in_sysfs = 0;
	kobj->state_add_uevent_sent = 0;
	kobj->state_remove_uevent_sent = 0;
	kobj->state_initialized = 1;
}
```
#注册kobject到sysfs中的实例#

### Sysfs
#简介#
sysfs：sysfs是 Linux 2.6 内核里的一个虚拟文件系统 (/sys)。它把设备和驱动的信息从内核的设备模块导出到用户空间 (userspace)。从该文件系统中，Linux 用户可以获取很多设备的属性。
#sysfs目录结构#
. block：过时的接口，按照sysfs设计理念，所有的设备都应该在/sys/device，这个目录只是为了提高兼容性设计，其中文件已全部替换为了符号链接
. sysfs中保证了系统中设备都只存在一个实例，所以class/ bus/等目录下都是符号链接


### Udev
Reference:https://www.ibm.com/developerworks/cn/linux/l-cn-udev/
udev文件系统在用户空间工作，它可以根据sysfs文件系统导出的信息（设备号（dev）等），动态建立和删除设备文件，而不再需要使用mknod来手动建立设备文件，也不必为查找设备号（尤其是驱动中动态申请产生的设备号）而头疼。
 1. udev完全在用户态工作，利用设备加入或移除时内核所发送的热插拔事件。在热插拔时，设备的详细信息会由内核输出到位于/sys的sysfs文件系统。udev的设备命名策略权限控制都在用户态完成的，它利用sysfs信息来进行创建设备文件节点。
2. udev根据系统中的硬件设备的状态动态更新设备文件，进行设备文件的创建和删除等。
3. 使用udev,/dev目录下就会只包含系统中真正存在的设备。所有在 sysfs 中显示的设备都可以由 udev 来创建节点。如果内核中增加了其它设备的支持，udev 也就自动地可以为它们工作了。
4. 结合#设备驱动模型#
+--------------------------------------------------------------+
+设备节点<--udev<--sysfs<--DDM<--kset+kobject-->构成内核DDM结构+
+--------------------------------------------------------------+
而总线、设备、驱动属于上层，驱动工程师不用知道底层 设备对象之间层次关系如何构建？？设备和驱动信息如何由内核导出到sysfs？？等等问题，这些都将由内核中的设备驱动模型处理
