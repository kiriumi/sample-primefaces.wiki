# reCAPTCHAを行うサイトの設定とサイトキー、プライベートキーを発行する
<https://www.google.com/recaptcha/admin/create>

# Content Security Policy を使用する場合、reCAPTHCAのAPIのオリジンを許可する
```
script-src 'unsafe-inline' 'strict-dynamic' https: http: *.googleapis.com
```

# クライアント側で、サブミット前にワンタイムトークンを取得し、サーバに送信する
```
<h:inputHidden id="recaptcha-token" value="#{sample.reCatpchaToken}" />

<script
    src="https://www.google.com/recaptcha/api.js?render={サイトキー}"></script>
<script>
    grecaptcha.ready(function() {
        grecaptcha.execute('{サイトキー}',
                {
                    action : 'reCatpcha' // JSFでは使用しないので、何でも良い
                }).then(function(token) {
            $('#recaptcha-token').val(token);
        });
    });
</script>
```
# サーバ側で、reCAPTHAに検証を依頼し、その結果を基にどう処理するか実装する
```
@Getter
@Setter
private String reCatpchaToken;

private Boolean isBot() {

    // reCATPCHAに検証をリクエストし
    UriBuilder uri = UriBuilder.fromUri("https://www.google.com/recaptcha/api/siteverify")
            .queryParam("secret", "{プライベートキー}")
            .queryParam("response", reCatpchaToken);

    Client client = ClientBuilder.newClient();
    String response = client.target(uri).request(MediaType.TEXT_PLAIN).get(String.class);
    ReCatpchaResponse json = JsonbBuilder.create().fromJson(StringEscapeUtils.unescapeJson(response),
            ReCatpchaResponse.class);

    // レスポンスから検証結果を調査する
    if ((json.isSuccess() && json.getScore().compareTo(BigDecimal.valueOf(0.6)) > 0
            && Objects.equal(json.getHostname(), request().getServerName()))) {
        return false;
    }
    return true;
}
```
```
package domain;

import java.math.BigDecimal;

import lombok.Getter;
import lombok.Setter;

public class ReCatpchaResponse {

	@Getter
	@Setter
	private boolean success;

	@Getter
	@Setter
	private String hostname;

	@Getter
	@Setter
	private BigDecimal score;

	@Getter
	@Setter
	private String action;

}
```