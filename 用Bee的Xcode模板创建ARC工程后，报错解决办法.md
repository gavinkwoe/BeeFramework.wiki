解决办法就是给BeeFramework的源文件加上编译条件，具体步骤如下：

1. 找到项目Target的`Build Phases`，然后展开`Compile Sources`

	![step-1](http://imglf1.ph.126.net/_BC3wgTSLHi34H-Lsez4iw==/6597596432727974668.png)

2. 选中所有BeeFramework的文件
	* 先选中第一个，然后滚到最下面找到最后一个文件，按着`shift`同时选中那个文件，这样就选中所有文件 （ 文件名后面的灰色字是文件的路径，带framework应该就是framework里的 ）

3. 在最后一个文件上双击鼠标，会弹出一个框，在里面输入
	
		-fno-objc-arc
		
   ![step-3](http://imglf1.ph.126.net/f9-2-e6Qi4N6jt2M4MSB_w==/6599270988935016316.png)

4. 再编译，无报错，ok！

本方法适用于所有非ARC的文件添加。