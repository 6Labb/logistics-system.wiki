<hr data-start="115" data-end="118" class="">
<h2 data-start="120" data-end="170" class="">🛠 트러블슈팅: FeignClient 응답 DTO와 내부 도메인 객체의 분리 필요성</h2>
<h3 data-start="172" data-end="183" class="">❗ 문제 상황</h3>
<p data-start="185" data-end="308" class="">우리 팀은 MSA 환경에서 <code data-start="200" data-end="213">FeignClient</code>를 통해 다른 서비스의 API를 호출하고 있었고,<br data-start="240" data-end="243">
외부 서비스에서 응답받은 데이터를 내부 도메인 객체(Entity 또는 내부 DTO)와 동일한 구조로 처리하고 있었다.</p>
<p data-start="310" data-end="358" class="">초기에는 별문제가 없어 보였지만, 점점 다음과 같은 <strong data-start="339" data-end="355">문제점이 드러나기 시작</strong>했다:</p>
<ul data-start="360" data-end="540">
<li data-start="360" data-end="405" class="">
<p data-start="362" data-end="405" class="">외부 API의 응답 필드가 변경되자, 내부 도메인까지 수정해야 하는 상황 발생</p>
</li>
<li data-start="406" data-end="457" class="">
<p data-start="408" data-end="457" class="">내부 비즈니스 로직에 사용되지 않는 외부 필드까지 그대로 끌고 오게 되어 코드가 복잡해짐</p>
</li>
<li data-start="458" data-end="494" class="">
<p data-start="460" data-end="494" class="">외부 API와 우리 도메인 간의 <strong data-start="478" data-end="490">불필요한 강결합</strong>이 생김</p>
</li>
<li data-start="495" data-end="540" class="">
<p data-start="497" data-end="540" class="">유지보수가 점점 어려워지고, 팀원들이 데이터 흐름을 추적하는 데 어려움을 겪음</p>
</li>
</ul>
<hr data-start="542" data-end="545" class="">
<h3 data-start="547" data-end="559" class="">🔍 원인 분석</h3>
<ul data-start="561" data-end="665">
<li data-start="561" data-end="617" class="">
<p data-start="563" data-end="617" class=""><code data-start="563" data-end="576">FeignClient</code>로 받은 외부 API 응답을 별도 처리 없이 바로 내부 도메인 객체로 매핑</p>
</li>
<li data-start="618" data-end="665" class="">
<p data-start="620" data-end="665" class="">외부 서비스와 내부 서비스 간의 <strong data-start="638" data-end="651">계층 구분이 없이</strong> DTO를 공유하거나 혼용</p>
</li>
</ul>
<p data-start="667" data-end="719" class="">이로 인해 <strong data-start="673" data-end="713">외부 API 변경 사항이 내부 시스템에 직접적인 영향을 주는 구조</strong>가 되어버림</p>
<hr data-start="721" data-end="724" class="">
<h3 data-start="726" data-end="737" class="">✅ 해결 방법</h3>
<p data-start="739" data-end="778" class="">튜터님의 조언을 바탕으로, 우리는 다음과 같은 방식으로 구조를 개선함:</p>
<h4 data-start="780" data-end="883" class="">1. <strong data-start="788" data-end="883">FeignClient 응답은 반드시 별도의 외부 전용 DTO(<code data-start="824" data-end="849">ExternalUserResponseDto</code>, <code data-start="851" data-end="874">ExternalOrderResponse</code> 등)로 받기</strong></h4>
<pre class="!overflow-visible" data-start="885" data-end="1075"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">java</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-java"><span><span><span class="hljs-meta">@FeignClient(name = "user-service")</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">interface</span></span><span> </span><span><span class="hljs-title class_">UserClient</span></span><span> {
    </span><span><span class="hljs-meta">@GetMapping("/users/{id}")</span></span><span>
    ApiResponseDto&lt;ExternalUserResponseDto&gt; </span><span><span class="hljs-title function_">getUser</span></span><span><span class="hljs-params">(<span class="hljs-meta">@PathVariable</span></span></span><span> Long userId);
}
</span></span></code></div></div></pre>
<h4 data-start="1077" data-end="1131" class="">2. <strong data-start="1085" data-end="1131">내부 서비스에서 사용하는 DTO는 별도로 설계하여, 외부 응답 DTO와 분리</strong></h4>
<pre class="!overflow-visible" data-start="1133" data-end="1251"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">java</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-java"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">InternalUserDto</span></span><span> {
    </span><span><span class="hljs-keyword">private</span></span><span> Long id;
    </span><span><span class="hljs-keyword">private</span></span><span> String slackId;
    </span><span><span class="hljs-comment">// 내부 요구사항에 맞게 필드 정의</span></span><span>
}
</span></span></code></div></div></pre>
<h4 data-start="1253" data-end="1308" class="">3. <strong data-start="1261" data-end="1308">Mapper 클래스 도입 → 외부 응답 DTO → 내부 DTO 변환 로직 처리</strong></h4>
<pre class="!overflow-visible" data-start="1310" data-end="1508"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">java</div><div class="sticky top-9"><div class="absolute bottom-0 right-0 flex h-9 items-center pr-2"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="복사"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>복사</button></span><span class="" data-state="closed"><button class="flex select-none items-center gap-1 px-4 py-1"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>편집</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre language-java"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">UserMapper</span></span><span> {
    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">static</span></span><span> InternalUserDto </span><span><span class="hljs-title function_">toDto</span></span><span><span class="hljs-params">(ExternalUserResponseDto external)</span></span><span> {
        </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-keyword">new</span></span><span> </span><span><span class="hljs-title class_">InternalUserDto</span></span><span>(external.getId(), external.getSlackId());
    }
}
</span></span></code></div></div></pre>
<hr data-start="1510" data-end="1513" class="">
<h3 data-start="1515" data-end="1530" class="">📌 실제 적용 결과</h3>
<ul data-start="1532" data-end="1706">
<li data-start="1532" data-end="1572" class="">
<p data-start="1534" data-end="1572" class="">외부 API 변경이 내부 로직에 <strong data-start="1552" data-end="1572">직접적인 영향을 주지 않게 됨</strong></p>
</li>
<li data-start="1573" data-end="1610" class="">
<p data-start="1575" data-end="1610" class="">내부 도메인은 <strong data-start="1583" data-end="1605">우리의 비즈니스 요구사항에만 집중</strong> 가능해짐</p>
</li>
<li data-start="1611" data-end="1661" class="">
<p data-start="1613" data-end="1661" class="">각 계층(DTO, Entity)의 책임이 명확해져 <strong data-start="1641" data-end="1661">코드 가독성과 유지보수성 향상</strong></p>
</li>
<li data-start="1662" data-end="1706" class="">
<p data-start="1664" data-end="1706" class="">팀원들이 <strong data-start="1669" data-end="1706">Feign 응답 문제를 빠르게 디버깅하고 해결할 수 있게 됨</strong></p>
</li>
</ul>
<hr data-start="1708" data-end="1711" class="">
<h3 data-start="1713" data-end="1729" class="">🎯 교훈 및 배운 점</h3>
<ul data-start="1731" data-end="1863">
<li data-start="1731" data-end="1768" class="">
<p data-start="1733" data-end="1768" class="">외부 API와 내부 도메인은 반드시 <strong data-start="1753" data-end="1763">명확히 분리</strong>해야 한다</p>
</li>
<li data-start="1769" data-end="1815" class="">
<p data-start="1771" data-end="1815" class="">단기적으로는 간단해 보여도, DTO 공유는 <strong data-start="1795" data-end="1815">장기적으로 리스크가 매우 크다</strong></p>
</li>
<li data-start="1816" data-end="1863" class="">
<p data-start="1818" data-end="1863" class="">Mapper를 도입하면, 변경 대응이 유연해지고 서비스 간 결합도를 줄일 수 있다</p>
</li>
</ul>
<hr data-start="1865" data-end="1868" class="">
<h3 data-start="1870" data-end="1879" class="">🔥 요약</h3>
<div class="overflow-x-auto contain-inline-size">
구분 | 적용 전 | 적용 후
-- | -- | --
외부 API 응답 처리 | 내부 Entity/DTO에 직접 매핑 | 외부 전용 DTO → 내부 DTO로 변환
구조적 문제 | 강결합, 유지보수 어려움 | 계층 분리, 유연한 구조
대응 방식 | 외부 변경 시 전체 영향 | Mapper를 통한 부분 대응 가능

</div>