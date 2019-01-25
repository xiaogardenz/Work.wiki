```
class weixin
{
 public function getSignPackage() {
        $this->appId = C('wx.AppID');
        $this->appSecret = C('wx.AppSecret');
        $jsapiTicket = $this->getJsApiTicket();
        $protocol = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off' || $_SERVER['SERVER_PORT'] == 443) ? "https://" : "http://";
        // TODO: 受服务器配置影响: Nginx 转发 Apache 导致无法识别 https 的影响
        // 暂时强行修改为 https
        $protocol = 'http://';
        $url = "$protocol$_SERVER[HTTP_HOST]$_SERVER[REQUEST_URI]";
        $timestamp = time();
        $nonceStr = random(16);
        // 这里参数的顺序要按照 key 值 ASCII 码升序排序
        $string = sprintf(
            "jsapi_ticket=%s&noncestr=%s&timestamp=%s&url=%s",
            $jsapiTicket,
            $nonceStr,
            $timestamp,
            $url
        );
        $signature = sha1($string);
        $signPackage = array(
            "appId"     => $this->appId,
            "nonceStr"  => $nonceStr,
            "timestamp" => $timestamp,
            "url"       => $url,
            "signature" => $signature,
            "rawString" => $string
        );
        return $signPackage;
    }

    private function getJsApiTicket() {
        $jsapiTicket = S('wechat_jsapi_ticket');
        if ($jsapiTicket === false) {
            $accessToken = $this->getAccessToken();
            $url = "https://api.weixin.qq.com/cgi-bin/ticket/getticket?type=jsapi&access_token=$accessToken";
            $res = json_decode($this->httpGet($url));
            if ($res->ticket) {
                S('wechat_jsapi_ticket', $res->ticket, 7000); // 有效期为7200秒
                return $res->ticket;
            }
        }
        return $jsapiTicket;

    }

    private function getAccessToken() {
        $accessToken = S('wechat_access_token');
        if ($accessToken === false) {
            $url = "https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=$this->appId&secret=$this->appSecret";
            $res = json_decode($this->httpGet($url));
            if ($res->access_token) {
                S('wechat_access_token', $res->access_token, 7000); // 有效期为7200秒
                return $res->access_token;
            }
        }
        return $accessToken;

    }

    private function httpGet($url) {
        $curl = curl_init();
        curl_setopt($curl, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($curl, CURLOPT_TIMEOUT, 500);
        // 为保证第三方服务器与微信服务器之间数据传输的安全性，所有微信接口采用https方式调用，必须使用下面2行代码打开ssl安全校验。
        // 如果在部署过程中代码在此处验证失败，请到 http://curl.haxx.se/ca/cacert.pem 下载新的证书判别文件。
        curl_setopt($curl, CURLOPT_SSL_VERIFYPEER, true);
        curl_setopt($curl, CURLOPT_SSL_VERIFYHOST, true);
        curl_setopt($curl, CURLOPT_URL, $url);

        $res = curl_exec($curl);
        curl_close($curl);

        return $res;
    }

}
```