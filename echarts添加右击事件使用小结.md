《echarts添加右击事件使用小结》
                           -----------给鼠标添加右击事件
由于历史版本原因，echarts2仍然有比较大的使用占比，项目用到图表的很多地方依然建立在echarts2版本之上。
这里主要讲解一下项目开发过程中对于不同版本的echarts图标添加右击事件；

1、echarts2实现
    在echarts2的版本是不支持自定义右击事件的，可通过修改源码来实现效果；
    涉及到的文件有config.js和echarts.js文件两部分修改；
    1）、config.js修改
    ```jsvascript
    EVENT: {
               // -------全局通用
               REFRESH: 'refresh',
               RESTORE: 'restore',
               RESIZE: 'resize',
               CLICK: 'click',
               DBLCLICK: 'dblclick',
               CONTEXTMENU: 'contextmenu',   #注册右击事件配置contextmenu
               HOVER: 'hover',
               MOUSEOUT: 'mouseout',

           },
     ```
    2）、echarts.js修改
    注册事件变量：
    var ZR_EVENT_LISTENS = [
          'CLICK', 'DBLCLICK', 'CONTEXTMENU', 'MOUSEOVER', 'MOUSEOUT',
          'DRAGSTART', 'DRAGEND', 'DRAGENTER', 'DRAGOVER', 'DRAGLEAVE', 'DROP'
      ];
     初始化构造函数中注册右击事件动作：
      Echarts.prototype = {
           _oncontextmenu: function (param) {
                  // document.oncontextmenu=stop;
                  if (param.target) {
                      var ecData = this._eventPackage(param.target);
                      if (ecData && ecData.seriesIndex != null) {
                          this._messageCenter.dispatch(ecConfig.EVENT.CONTEXTMENU, param.event, ecData, this);
                      }

                  }
              }
      }
     3）、页面调用
      var ec = require('echarts');
      var chart = ec.init(document.getElementById("tree"));
      chart.setOption(option);
      #添加右击事件
      var ecConfig = require('echarts/config');
      chart.on(ecConfig.EVENT.CONTEXTMENU, showMenu);
      function showMenu(param){
         console.log('param===',param);
      }
      在看页面效果出现自定义右击效果；

      4）、去掉默认的右击属性；
      会发现默认的右击事件效果还在，还是会出现默认的右击事件，保存图片等；
      所以需要先屏蔽默认的右击事件，再调用自定义右击事件；
      //去除默认的鼠标事件
      var tree = document.getElementById("tree");
      tree.oncontextmenu = function() { return false; };

      这样一个基于echarts2版本的完整右击特效就实现了。

2、echarts3实现
   查看官网echarts3的api发现在EVENT列表已将contextmenu事件收录手册，只需引用on方法添加contextmenu事件即可；
   1)、添加事件：
      通过on方法；
      //新加上鼠标右击事件
      myChart.on('contextmenu', showMenu);
      function showMenu(param){
         console.log('param===',param);
      }
      在看页面效果，出现自定义右击效果；
    2）、去掉默认的右击属性；
      同样的问题，会发现默认的右击事件效果还在，还是会出现默认的右击事件，保存图片等；
      //去除默认的鼠标事件
      var tree = document.getElementById("tree");
      tree.oncontextmenu = function() { return false; };
    即可实现效果。
    
3、动态获取右击坐标；
    目标：右击显示一个自定义小菜单，鼠标移出时菜单隐藏；
    
    js：
    打印鼠标的右击参数，其中的event提供一些基础的坐标属性；
    对于echarts2和3版本获取坐标的参数位置与格式有所不同，需区别对待：
    部分参数：type："contextmenu"，offsetX：200，offsetY：140等；
    取鼠标右击的坐标offsetX，offsetY；
    function showMenu(param){
       console.log('p==============',param);
       var menu = document.getElementById("struct_menu");
       var event = param.event;
       menu.style.left =  event.offsetX + 'px';
       menu.style.top = event.offsetY + 20 + 'px';
       menu.style.display = "block";
    }
    html:
    <div id="struct_menu" onMouseLeave="this.style.display = 'none';">
       <ul>
           <li id="struct_add" onMouseOver="this.style.background = '#4486cc';" onMouseOut="this.style.background = '#fff';">
               <font size="2" color="black">新建单位</font>
           </li>
      </ul>
    </div>
   上述方案是在鼠标移出时菜单隐藏，有个问题onMouseOver事件一直未触发，菜单就不会隐藏；
   完善修改：
   添加点击事件主动隐藏菜单；
   chart.on('click', hideMenu);
   function hideMenu(param) {
       var menu = document.getElementById("struct_menu");
       menu.style.display = "none";
   }
   

            
    
    