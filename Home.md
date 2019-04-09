## 引入SmartShow
[回到模块导航](#模块导航)<br/>
1. 在Project的gradle文件中<br/>
<pre><code>
allprojects {

    repositories {

        ...

        maven { url 'https://jitpack.io' }

    }

}
</code></pre>
2. 在Module的gradle文件中<br/><br/>
第一种方式，引入所有模块
<pre><code>

    implementation ('com.github.the-pig-of-jungle.smart-show:all:2.6.7'){
    
        exclude group: 'com.android.support'
        
    }
        
        //添加与你项目匹配的design依赖库的相应版本
        
        implementation 'com.android.support:design:x.y.z'
        
</code></pre>
   第二种方式，自由引入各个模块<br/>

<pre><code>
    //smart toast
    
    implementation 'com.github.the-pig-of-jungle.smart-show:toast:2.6.7'
</code></pre>

<pre><code>
    // smart dialog
    
    implementation 'com.github.the-pig-of-jungle.smart-show:dialog:2.6.7'
</code></pre>

<pre><code>  
    // smart topbar
    
    implementation('com.github.the-pig-of-jungle.smart-show:topbar:2.6.7') {
    
        exclude group: 'com.android.support'
        
    }
    
    //添加与你项目匹配的design依赖库的相应版本
            
    implementation 'com.android.support:design:x.y.z'
</code></pre>

<pre><code>
    // smart snackbar
    
    implementation('com.github.the-pig-of-jungle.smart-show:snackbar:2.6.7') {
    
        exclude group: 'com.android.support'
        
    }
    
    //添加与你项目匹配的design依赖库的相应版本
                
    implementation 'com.android.support:design:x.y.z'
</code></pre>
3. 在Application的onCreate方法中初始化<br/>
<pre><code>
        SmartShow.init(this);
</code></pre>