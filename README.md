from pathlib import Path

html = """
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Método Elite</title>
<style>
body{margin:0;font-family:Arial,sans-serif;background:#f5f5f5;color:#222}
.hero{
background:linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.6)),
url('https://images.unsplash.com/photo-1520607162513-77705c0f0d4a?auto=format&fit=crop&w=1200&q=80');
background-size:cover;background-position:center;
color:white;text-align:center;padding:90px 20px}
.hero h1{font-size:48px}
.container{max-width:1000px;margin:auto;padding:20px}
.card{background:white;border-radius:12px;padding:25px;margin:20px 0;box-shadow:0 2px 10px rgba(0,0,0,.1)}
.btn{display:inline-block;background:#d4af37;color:black;padding:16px 28px;text-decoration:none;border-radius:10px;font-weight:bold}
.price{font-size:40px;color:#d4af37}
img{max-width:100%;border-radius:12px}
.center{text-align:center}
li{margin:10px 0}
</style>
</head>
<body>

<section class="hero">
<h1>💰 MÉTODO ELITE</h1>
<p>Aprenda estratégias para criar renda extra pela internet</p>
<br>
<a class="btn" href="https://pay.kiwify.com.br/aTvH80z">QUERO ACESSAR AGORA</a>
</section>

<div class="container">

<div class="card">
<img src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?auto=format&fit=crop&w=1200&q=80">
</div>

<div class="card">
<h2>O que você vai aprender</h2>
<ul>
<li>Como encontrar oportunidades online</li>
<li>Estratégias para divulgar produtos digitais</li>
<li>Como usar Instagram e outras redes sociais</li>
<li>Organização e produtividade</li>
<li>Erros comuns dos iniciantes</li>
</ul>
</div>

<div class="card center">
<h2>Oferta Especial</h2>
<p class="price">R$ 19,90</p>
<p>Acesso imediato ao e-book digital.</p>
<a class="btn" href="https://pay.kiwify.com.br/aTvH80z">COMPRAR AGORA</a>
</div>

<div class="card">
<h2>Perguntas Frequentes</h2>
<p><b>Preciso ter experiência?</b><br>Não. O material foi criado para iniciantes.</p>
<p><b>Como recebo?</b><br>Após a compra, o acesso é enviado digitalmente.</p>
</div>

<div class="card center">
<h2>Comece Hoje</h2>
<p>Invista no seu aprendizado e descubra novas possibilidades na internet.</p>
<a class="btn" href="https://pay.kiwify.com.br/aTvH80z">GARANTIR MEU ACESSO</a>
</div>

</div>
</body>
</html>
"""
path="/mnt/data/Metodo_Elite_Profissional.html"
Path(path).write_text(html,encoding="utf-8")
print(path)
