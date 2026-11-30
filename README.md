1-Diferença entre .atividade.destaque e .atividade .destaque:
.atividade.destaque (sem espaço): seleciona um único elemento que possui as duas classes ao mesmo tempo. No HTML, alcança o primeiro artigo: <article class="atividade destaque">.
.atividade .destaque (com espaço): usa o combinador de descendente e busca um elemento com a classe .destaque dentro de um elemento .atividade. No HTML fornecido, nenhum elemento corresponde a esse seletor.

2-Por que .atividade p alcança nove elementos e .atividade > p alcança seis:
.atividade p (descendente): seleciona todos os <p> dentro de .atividade, em qualquer nível de profundidade. Como cada um dos 3 artigos tem 3 parágrafos (2 fora da div + 1 dentro de <div class="detalhes">), o seletor alcança 
3×3=9 elementos.
.atividade > p (filho direto): seleciona apenas os <p> cujo pai imediato é <article class="atividade">. Os 3 parágrafos que estão dentro de <div class="detalhes"> ficam de fora, restando 
3×2=6 elementos.

3-Diferença entre + e ~ e o que os elementos precisam ter em comum:
O que têm em comum: em ambos os casos, os elementos precisam ser irmãos, ou seja, ter exatamente o mesmo elemento pai no HTML.
+ (irmão adjacente): seleciona apenas o elemento que vem imediatamente após o primeiro (no HTML, o <p class="horario"> que vem logo depois do <h3>).
~ (irmão posterior geral): seleciona todos os elementos irmãos que vêm depois do primeiro, estejam ou não colados nele (no HTML, alcança tanto o <p class="horario"> quanto o parágrafo de descrição logo abaixo).

4-Em input:checked + span, qual elemento recebe a formatação:
Quem recebe a formatação (color: #166534; font-weight: bold;) é o <span> ("Tenho interesse na oficina de CSS.") que vem imediatamente após o <input>, quando o checkbox está marcado (:checked).

5-Por que o aviso continua azul mesmo se uma regra .recado com outra cor for movida para o final:
Por causa da especificidade dos seletores: o seletor de ID (#aviso, especificidade 1,0,0) tem peso maior que o seletor de classe (.recado, especificidade 0,1,0). A ordem no arquivo CSS só desempata regras que têm a mesma especificidade.
