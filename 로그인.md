<h2>[POST] ~/api/v1/members/sign</h2>

<h2>Request</h2>
<h3>Request-Header</h3>


이름 | 태그
-- | --
applicaion/json | applicaion/json


<h3>200 OK</h3>
<pre><code class="language-jsx">{
    &quot;success&quot;: true,
    &quot;message&quot;: &quot;로그인 성공&quot;,
    &quot;data&quot;: {
        &quot;memberId&quot;: 1
    }
}
</code></pre>
<h3>404 Not Found</h3>
<pre><code class="language-jsx">{
    &quot;success&quot;: false,
    &quot;message&quot;: &quot;존재하지 않는 유저입니다.&quot;,
    &quot;data&quot;: null
}
</code></pre>
