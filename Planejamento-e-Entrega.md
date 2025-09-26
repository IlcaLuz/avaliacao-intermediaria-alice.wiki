<h1 data-start="158" data-end="182">Planejamento e Entrega</h1>
<h2 data-start="184" data-end="193">Etapas</h2>
<ol data-start="194" data-end="349">
<li data-start="194" data-end="221">
<p data-start="197" data-end="221">Criação do storyboard.</p>
</li>
<li data-start="222" data-end="267">
<p data-start="225" data-end="267">Definição de classes, objetos e métodos.</p>
</li>
<li data-start="268" data-end="296">
<p data-start="271" data-end="296">Implementação no Alice.</p>
</li>
<li data-start="297" data-end="323">
<p data-start="300" data-end="323">Documentação na Wiki.</p>
</li>
<li data-start="324" data-end="349">
<p data-start="327" data-end="349">Exportação do vídeo.</p>
</li>
</ol>
<hr data-start="351" data-end="354">
<h2 data-start="356" data-end="365">Papéis</h2>
<ul data-start="366" data-end="544">
<li data-start="366" data-end="419">
<p data-start="368" data-end="419"><strong data-start="368" data-end="379">Roteiro</strong>: definição da narrativa e storyboard.</p>
</li>
<li data-start="420" data-end="500">
<p data-start="422" data-end="500"><strong data-start="422" data-end="434">Animação</strong>: construção no Alice (criação de personagens, cenas e métodos).</p>
</li>
<li data-start="501" data-end="544">
<p data-start="503" data-end="544"><strong data-start="503" data-end="519">Documentação</strong>: Wiki e diagramas UML.</p>
</li>
</ul>
<hr data-start="546" data-end="549">
<h2 data-start="551" data-end="565">Entregáveis</h2>
<ul data-start="566" data-end="793">
<li data-start="566" data-end="597">
<p data-start="568" data-end="597"><strong data-start="568" data-end="582">Storyboard</strong> (esta Wiki).</p>
</li>
<li data-start="598" data-end="640">
<p data-start="600" data-end="640"><strong data-start="600" data-end="612">Animação</strong> (vídeo de 3 a 5 minutos).</p>
</li>
<li data-start="641" data-end="681">
<p data-start="643" data-end="681"><strong data-start="643" data-end="671">Arquivo do projeto Alice</strong> (.a3p).</p>
</li>
<li data-start="682" data-end="742">
<p data-start="684" data-end="742"><strong data-start="684" data-end="691">UML</strong> explicando os conceitos de Orientação a Objetos.</p>
</li>
<li data-start="743" data-end="793">
<p data-start="745" data-end="793"><strong data-start="745" data-end="764">Relatório final</strong> com justificativa dos ODS.</p>
</li>
</ul>
<hr data-start="795" data-end="798">
<h2 data-start="800" data-end="841">Planejamento da Implementação no Alice</h2>
<h3 data-start="843" data-end="880">1. Definição de Classes e Objetos</h3>
<ul data-start="881" data-end="1434">
<li data-start="881" data-end="1030">
<p data-start="883" data-end="913"><strong data-start="883" data-end="911">Personagem (superclasse)</strong></p>
<ul data-start="916" data-end="1030">
<li data-start="916" data-end="976">
<p data-start="918" data-end="976">Atributos: <code data-start="929" data-end="935">nome</code>, <code data-start="937" data-end="945">idioma</code>, <code data-start="947" data-end="955">emoção</code>, <code data-start="957" data-end="973">temDispositivo</code>.</p>
</li>
<li data-start="979" data-end="1030">
<p data-start="981" data-end="1030">Métodos: <code data-start="990" data-end="999">falar()</code>, <code data-start="1001" data-end="1010">ouvir()</code>, <code data-start="1012" data-end="1027">reagirFalha()</code>.</p>
</li>
</ul>
</li>
<li data-start="1032" data-end="1248">
<p data-start="1034" data-end="1064"><strong data-start="1034" data-end="1062">Subclasses de Personagem</strong></p>
<ul data-start="1067" data-end="1248">
<li data-start="1067" data-end="1111">
<p data-start="1069" data-end="1111">Criança → reage desenhando/gesticulando.</p>
</li>
<li data-start="1114" data-end="1148">
<p data-start="1116" data-end="1148">Idosa → reage falando devagar.</p>
</li>
<li data-start="1151" data-end="1195">
<p data-start="1153" data-end="1195">Comerciante → reage com cartazes/ícones.</p>
</li>
<li data-start="1198" data-end="1248">
<p data-start="1200" data-end="1248">Prefeita → reage criando regras e organizando.</p>
</li>
</ul>
</li>
<li data-start="1250" data-end="1361">
<p data-start="1252" data-end="1277"><strong data-start="1252" data-end="1275">DispositivoTradutor</strong></p>
<ul data-start="1280" data-end="1361">
<li data-start="1280" data-end="1320">
<p data-start="1282" data-end="1320">Atributos: <code data-start="1293" data-end="1301">status</code>, <code data-start="1303" data-end="1317">idiomaPadrão</code>.</p>
</li>
<li data-start="1323" data-end="1361">
<p data-start="1325" data-end="1361">Método: <code data-start="1333" data-end="1358">traduzir(msg, de, para)</code>.</p>
</li>
</ul>
</li>
<li data-start="1363" data-end="1434">
<p data-start="1365" data-end="1377"><strong data-start="1365" data-end="1375">Cidade</strong></p>
<ul data-start="1380" data-end="1434">
<li data-start="1380" data-end="1434">
<p data-start="1382" data-end="1434">Métodos: <code data-start="1391" data-end="1408">cairBugGlobal()</code>, <code data-start="1410" data-end="1431">restaurarServicos()</code>.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1436" data-end="1439">
<h3 data-start="1441" data-end="1471">2. Implementação das Cenas</h3>
<ul data-start="1472" data-end="2450">
<li data-start="1472" data-end="1593">
<p data-start="1474" data-end="1506"><strong data-start="1474" data-end="1504">Cena 1 (Avenida Futurista)</strong></p>
<ul data-start="1509" data-end="1593">
<li data-start="1509" data-end="1541">
<p data-start="1511" data-end="1541">Personagens usam tradutores.</p>
</li>
<li data-start="1544" data-end="1593">
<p data-start="1546" data-end="1593">Narração inicial: “Ninguém mais competente…”.</p>
</li>
</ul>
</li>
<li data-start="1595" data-end="1702">
<p data-start="1597" data-end="1619"><strong data-start="1597" data-end="1617">Cena 2 (Mercado)</strong></p>
<ul data-start="1622" data-end="1702">
<li data-start="1622" data-end="1664">
<p data-start="1624" data-end="1664">Comércio rápido com tradutores ativos.</p>
</li>
<li data-start="1667" data-end="1702">
<p data-start="1669" data-end="1702">Mostra dependência tecnológica.</p>
</li>
</ul>
</li>
<li data-start="1704" data-end="1860">
<p data-start="1706" data-end="1745"><strong data-start="1706" data-end="1743">Cena 3 (Praça – Conflito inicial)</strong></p>
<ul data-start="1748" data-end="1860">
<li data-start="1748" data-end="1782">
<p data-start="1750" data-end="1782">Criança tenta falar com Idosa.</p>
</li>
<li data-start="1785" data-end="1836">
<p data-start="1787" data-end="1836">Tradutor falha (<code data-start="1803" data-end="1832">statusTradutor = "FALHANDO"</code>).</p>
</li>
<li data-start="1839" data-end="1860">
<p data-start="1841" data-end="1860">Tela exibe “???”.</p>
</li>
</ul>
</li>
<li data-start="1862" data-end="1964">
<p data-start="1864" data-end="1904"><strong data-start="1864" data-end="1902">Cena 5 (Praça – Início da solução)</strong></p>
<ul data-start="1907" data-end="1964">
<li data-start="1907" data-end="1929">
<p data-start="1909" data-end="1929">Criança usa gesto.</p>
</li>
<li data-start="1932" data-end="1964">
<p data-start="1934" data-end="1964">Idosa compreende lentamente.</p>
</li>
</ul>
</li>
<li data-start="1966" data-end="2098">
<p data-start="1968" data-end="2012"><strong data-start="1968" data-end="2010">Cena 7 (Prefeitura – Regras de Escuta)</strong></p>
<ul data-start="2015" data-end="2098">
<li data-start="2015" data-end="2062">
<p data-start="2017" data-end="2062">Prefeita chama método <code data-start="2039" data-end="2059">apresentarRegras()</code>.</p>
</li>
<li data-start="2065" data-end="2098">
<p data-start="2067" data-end="2098">Multidão acena positivamente.</p>
</li>
</ul>
</li>
<li data-start="2100" data-end="2215">
<p data-start="2102" data-end="2142"><strong data-start="2102" data-end="2140">Cena 8 (Ruas – Oficinas de Escuta)</strong></p>
<ul data-start="2145" data-end="2215">
<li data-start="2145" data-end="2174">
<p data-start="2147" data-end="2174">Oficinas de escuta ativa.</p>
</li>
<li data-start="2177" data-end="2215">
<p data-start="2179" data-end="2215">Narrador: “A paz começou quando…”.</p>
</li>
</ul>
</li>
<li data-start="2217" data-end="2349">
<p data-start="2219" data-end="2260"><strong data-start="2219" data-end="2258">Cena 9 (Cidade à noite – Resolução)</strong></p>
<ul data-start="2263" data-end="2349">
<li data-start="2263" data-end="2302">
<p data-start="2265" data-end="2302">Personagens conversam sem tradutor.</p>
</li>
<li data-start="2305" data-end="2349">
<p data-start="2307" data-end="2349">Diálogo final: “Você me ouviu?” → “Sim.”</p>
</li>
</ul>
</li>
<li data-start="2351" data-end="2450">
<p data-start="2353" data-end="2382"><strong data-start="2353" data-end="2380">Cena 10 (Cartela Final)</strong></p>
<ul data-start="2385" data-end="2450">
<li data-start="2385" data-end="2414">
<p data-start="2387" data-end="2414">Mensagem com ODS 10 e 16.</p>
</li>
<li data-start="2417" data-end="2450">
<p data-start="2419" data-end="2450">Música suave de encerramento.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2452" data-end="2455">
<h3 data-start="2457" data-end="2511">3. Aplicação dos Conceitos de Orientação a Objetos</h3>
<ul data-start="2512" data-end="2981">
<li data-start="2512" data-end="2613">
<p data-start="2514" data-end="2613"><strong data-start="2514" data-end="2525">Herança</strong>: Personagem como superclasse; Criança, Idosa, Comerciante e Prefeita como subclasses.</p>
</li>
<li data-start="2614" data-end="2710">
<p data-start="2616" data-end="2710"><strong data-start="2616" data-end="2632">Polimorfismo</strong>: método <code data-start="2641" data-end="2656">reagirFalha()</code> implementado de forma diferente em cada personagem.</p>
</li>
<li data-start="2711" data-end="2802">
<p data-start="2713" data-end="2802"><strong data-start="2713" data-end="2731">Encapsulamento</strong>: atributos como <code data-start="2748" data-end="2756">emoção</code> e <code data-start="2759" data-end="2767">idioma</code> privados, acessados via métodos.</p>
</li>
<li data-start="2803" data-end="2885">
<p data-start="2805" data-end="2885"><strong data-start="2805" data-end="2818">Abstração</strong>: método <code data-start="2827" data-end="2839">traduzir()</code> simplifica a lógica do tradutor automático.</p>
</li>
<li data-start="2886" data-end="2981">
<p data-start="2888" data-end="2981"><strong data-start="2888" data-end="2914">Persistência de Estado</strong>: <code data-start="2916" data-end="2932">statusTradutor</code> permanece em “FALHANDO” até a resolução final.</p>
</li>
</ul>
<hr data-start="2983" data-end="2986">
<h2 data-start="2988" data-end="3001">Cronograma</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Etapa | Semana | Responsável
-- | -- | --
Criação do storyboard | 1 | Roteiro
Definição de classes/objetos | 2 | Documentação
Implementação no Alice | 3 | Animação
Documentação na Wiki | 4 | Todos
Exportação do vídeo | 5 | Animação + Revisão

</div></div>
<hr data-start="3409" data-end="3412">
<h2 data-start="3414" data-end="3439">Critérios de Avaliação</h2>
<ul data-start="3440" data-end="3693">
<li data-start="3440" data-end="3485">
<p data-start="3442" data-end="3485">Criatividade e originalidade da história.</p>
</li>
<li data-start="3486" data-end="3526">
<p data-start="3488" data-end="3526">Clareza e organização do storyboard.</p>
</li>
<li data-start="3527" data-end="3583">
<p data-start="3529" data-end="3583">Respeito aos princípios éticos e de boa convivência.</p>
</li>
<li data-start="3584" data-end="3632">
<p data-start="3586" data-end="3632">Adequação ao público-alvo (todas as idades).</p>
</li>
<li data-start="3633" data-end="3693">
<p data-start="3635" data-end="3693">Correta aplicação dos conceitos de Orientação a Objetos.</p>
</li>
</ul>
