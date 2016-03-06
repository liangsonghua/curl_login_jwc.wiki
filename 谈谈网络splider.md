//php页面获取方法:fopen file_get_contents curl socket snoopy
  class CuteCrawler{
  	 public function getContentByOpen($url){
        $file=fopen($url,"r");
        $content="";
        if($file){
              while(($buffer=fgets($file,10240))!==FALSE){
              	$content=$content.$buffer;
              }
              if(!feof($file)){
                 throw new Exception('Could not open file somefile.txt');
              }
              fclose($file);
        }
        return $content;
  	 }
  	 //解析内容
  	 public function extractpage($page){
	  	 $matches=array();
	  	 /*
		    <strong>工作经历</strong><br/>
		    请至少要填写你最近的工作经历；完整的工作经历更能够吸 引企业邀约；<br/>
	  	 */
	  	 preg_match("/<strong>作品展示<\/strong><br\/>(\n)(.*)(<br\/>)/", $page,$matches);
	  	 echo $matches[2];
    }
    //链接扩展:全部扩展、按照类型扩展、按照域名扩展、按要求选择扩展
   //因为我们不可能把友情连接的地址的内容也获取
    public function extractLink($page){
    	/*
 <a class="footer_app" href="http://www.lagou.com/app/download.html" rel="nofollow">拉勾APP<span>new
    	*/
      $matches=array();
      preg_match_all('/<a class=\"footer_app\" href=\"http:\/\/www\.lagou\.com\/app\/download\.html\" rel=\"nofollow\">(.*)<span>/', $page,$matches,PREG_PATTERN_ORDER);
	  	 for($i=0;$i<count($matches[0]);$i++){
	  	 	 echo $matches[1][$i];
	  	 	 echo "<br/>";
	  	 }
    }
    //链接池:链接库，存储链接，去重(md5对比)，优先级
    //实践方案:数据库 redis 内存集合等
    /*****分隔线************************************/
    //在定时系统中特别需要考虑以下方面
    //调度
    //速度控制 sleep(seconds)
    //优先级控制 
    //多代理分发:hash随机
  }