一： 添加ARM64  图1-1

![1-1](https://cloud.githubusercontent.com/assets/6572289/5640488/f155593c-9660-11e4-8bd6-62b348bc919a.png)

                                                   图1-1

二： 把JSONKit.m中所有xxx->isa修改为object_getClass(xxx).

三： 替换支付宝SDK

四： 替换友盟SDK

五： 替换微信SDK

六： 在NSObject+BeeExtension.h中添加：  

      typedef void ( *ImpFuncType )( id a, SEL b, void * c );    图 1-2

![1-2](https://cloud.githubusercontent.com/assets/6572289/5640566/f9051ad6-9661-11e4-97b9-927997183aaf.png)

                                                   图1-2

七： 将文件Bee_UISianalBus.m中 图1-3  中的代码替换为 图1-4中的代码：

![1-3](https://cloud.githubusercontent.com/assets/6572289/5640608/7b5e96e2-9662-11e4-9471-9ff49de16f4f.png)

                                                   图1-3

![1-4](https://cloud.githubusercontent.com/assets/6572289/5640626/ca9795ce-9662-11e4-8924-eef2c360c74f.png)

                                                   图1-4

八： 将文件NSObject+BeeExtension.mm中 方法- (void)performSelectorAlongChain:(SEL)sel的代码 图：1-5中  替换为 图：1-6中代码   方法- (void)performSelectorAlongChainReversed:(SEL)sel的代码 图 1-7  替换为 图 1-8中代码

![1-5](https://cloud.githubusercontent.com/assets/6572289/5640642/1550867a-9663-11e4-8fdb-ad317e4c7a21.png)

                                                  图1-5

![1-6](https://cloud.githubusercontent.com/assets/6572289/5640664/7cafb4ee-9663-11e4-806b-f298bfdad99e.png)

                                                  图1-6

![1-7](https://cloud.githubusercontent.com/assets/6572289/5640675/a72cb370-9663-11e4-9734-85583a6bce98.png)

                                                  图1-7

![1-8](https://cloud.githubusercontent.com/assets/6572289/5640700/124f5a18-9664-11e4-810a-0079be0dab50.png)

                                                  图1-8

九： 在NSObject+BeeExtension.mm文件中添加两个方法 图1-9

![1-9](https://cloud.githubusercontent.com/assets/6572289/5640754/184bcf0e-9665-11e4-809a-4a73f2072592.png)

                                                  图1-9

十： 把所有使用objc_msgSend的地方都替换成在第九步中新添加的方法
例如： 下面两图（1-10，1-11）分别是两个方法的使用方式：

![1-10](https://cloud.githubusercontent.com/assets/6572289/5640758/3f89f712-9665-11e4-93fc-b32050ce025a.png)

                                                 图1-10


![1-11](https://cloud.githubusercontent.com/assets/679824/5641391/2aa8b442-9673-11e4-9d2c-4ab7db870b56.png)

                                                 图1-11