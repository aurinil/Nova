# Nova
Oi
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Start Ar Condicionado</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f5f5f5;
}

header{
    background:#0077cc;
    color:white;
    text-align:center;
    padding:30px;
}

header h1{
    font-size:2rem;
}

header p{
    margin-top:10px;
}

.galeria{
    max-width:1200px;
    margin:40px auto;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:20px;
    padding:20px;
}

.card{
    background:white;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 2px 8px rgba(0,0,0,0.2);
}

.card img{
    width:100%;
    height:250px;
    object-fit:cover;
}

.card .texto{
    padding:15px;
}

.card h3{
    margin-bottom:10px;
    color:#0077cc;
}

footer{
    background:#222;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:30px;
}
</style>
</head>

<body>

<header>
    <h1>START AR CONDICIONADO</h1>
    <p>Instalação, manutenção e higienização de ar-condicionado</p>
</header>

<section class="galeria">

    <div class="card">
        <img src="foto1.jpg" alt="Serviço 1">
        <div class="texto">
            <h3>Instalação</h3>
            <p>Instalação profissional de equipamentos residenciais e comerciais.</p>
        </div>
    </div>

    <div class="card">
        <img src="foto2.jpg" alt="Serviço 2">
        <div class="texto">
            <h3>Manutenção</h3>
            <p>Serviços preventivos e corretivos para maior durabilidade do aparelho.</p>
        </div>
    </div>

    <div class="card">
        <img src="foto3.jpg" alt="Serviço 3">
        <div class="texto">
            <h3>Higienização</h3>
            <p>Limpeza completa para melhorar a qualidade do ar.</p>
        </div>
    </div>

</section>

<footer>
    <p>📞 WhatsApp: (15) 99762-8250</p>
</footer>

</body>
</html>
