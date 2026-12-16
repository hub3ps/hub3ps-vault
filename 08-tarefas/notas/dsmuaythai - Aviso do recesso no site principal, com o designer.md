---
title: "Aviso do recesso no site principal da DS, com o designer"
status: a-fazer
cliente: dsmuaythai
due: 2026-12-18
tags:
  - task
  - gui
dateCreated: 2026-12-16
---
O `dsmuaythaisquad.com` é WordPress + Elementor, com o designer da academia, e não há acesso nosso registrado. O Guilherme manda o código abaixo ao designer, ou consegue o acesso. Entra num widget HTML do Elementor, no topo do site (de preferência no cabeçalho, para aparecer em todas as páginas). Some sozinho em 04/01/2027, hora de Boston.

```html
<!-- Holiday notice. Hides itself on January 4, 2027 (Boston time). Safe to delete after that. -->
<div id="ds-holiday" role="note" style="background:#141416;border-bottom:3px solid #FFAF0B;color:#F2F2F3;padding:14px 20px;text-align:center;font-size:16px;line-height:1.5">
  <strong style="color:#FFAF0B;text-transform:uppercase;letter-spacing:.03em">Holiday break</strong><br>
  We're closed <strong>December 24 to January 3</strong>. Last classes are Wednesday, December 23, and we're back on Monday, January 4.
</div>
<script>
  if (Date.now() >= Date.parse("2027-01-04T00:00:00-05:00")) document.getElementById("ds-holiday").remove();
</script>
```

Nas páginas que são nossas (trial e bio), o aviso foi feito em 16/12, ver o log do cliente.
