场景：
  js动态添加li列表，在安卓及ipad场景卡顿。
  环境：支付宝
问题表现：
  1. ipad 屏幕旋转后 列表及其卡顿 
  2. 安卓机 打开列表即表现卡顿
解决办法： 
  针对1： 添加属性 -webkit-overflow-scrolling : touch;
  针对2： 在滚动窗添加 transform:translate3d(0,0,0)； 开启GPU渲染加速 
参考网址：http://blog.bingo929.com/transform-translate3d-translatez-transition-gpu-hardware-acceleration.html
