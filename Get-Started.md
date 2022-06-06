[latest-release]: https://github.com/docer-savior/docer-savior-idea-plugin/releases/latest

# How do I get started?

## 1. Install the plugin
### zip package installation
Download the zip package from the latest [Release][latest-release] page, then open IDEA, go to Settings --> Plugins --> Pinion --> Install Plugin from Disk  
![zip](https://github.com/docer-savior/docer-savior-idea-plugin/raw/master/parts/imgs/install-plugin-from-disk.png)

### Marketplace Installation
Open IDEA, go to Settings --> Plugins, select Marketplace, enter docer savior and click Install  
![Marketplace](https://github.com/docer-savior/docer-savior-idea-plugin/raw/master/parts/imgs/install-from-marketplace.png)

## 2. Open a Spring MVC or Dubbo project
It is recommended to open the example project I specially prepared: [docer-savior-plugin-usage-examples](https://github.com/docer-savior/docer-savior-plugin-usage-examples)  

```shell
git clone https://github.com/docer-savior/docer-savior-plugin-usage-examples
````

## 3. Generate documentation
Find a Controller or RPC interface class,  
Such as `cn.gudqs.example.docer.restful.user.controller.UserController`  
Right-click on the class name and click Generate Api Interface Doc  
![img.png](https://github.com/docer-savior/docer-savior-idea-plugin/raw/master/parts/imgs/gen-doc-by-class.png)  
The document is as follows  
![img.png](https://github.com/docer-savior/docer-savior-idea-plugin/raw/master/parts/imgs/markdown-doc-user.png)  


## 4. Batch document generation and more
Right-click directly on the project (or a directory/a class/any multi-selection), and then click the corresponding button, as shown below  
![img.png](https://github.com/docer-savior/docer-savior-idea-plugin/raw/master/parts/imgs/gen-doc-batch.png)  

Suppose I click Batch Generate Api Interface Doc, I will get a folder, the Markdown interface document of the molecule folder by module (can be customized, the default is the last two levels of registration), as shown below  
![img.png](https://github.com/docer-savior/docer-savior-idea-plugin/raw/master/parts/imgs/markdown-doc-batch.png)  

## 5. Search APIs through Search Everywhere
Double-click `Shift` to enter `Search Everywhere` and switch to Api, or use the shortcut keys `Ctrl + \ ` or `Ctrl + Alt + N` to enter the interface as shown below.  
At this point you can search and jump to the interface by url or interface description.

![img.png](https://github.com/docer-savior/docer-savior-idea-plugin/raw/master/parts/imgs/search-everywhere-api.png)