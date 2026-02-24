<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Galeria Secreta</title>
    <style>
        /* VARIÁVEIS: Mude aqui e muda no site todo */
        :root {
            --cor-fundo-1: #e74242;
            --cor-fundo-2: #098b1b;
            --cor-item-topo: #f7d565;
            --cor-item-base: #131111;
            --fonte-principal: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            margin: 0;
            padding: 0;
            font-family: var(--fonte-principal);
            background-color: #222;
            overflow-x: hidden;
        }

        /* CONTAINER: Usando min-height para nunca cortar o fundo */
        .container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 40px;
            padding: 50px;
            min-height: 100vh;
            background: linear-gradient(135deg, var(--cor-fundo-1), var(--cor-fundo-2));
            box-sizing: border-box;
        }

        /* LINKS: Reset de estilo */
        a {
            text-decoration: none;
            color: white;
            perspective: 1000px; /* Para efeitos 3D se quiser adicionar depois */
        }

        /* ITENS: Agora com efeito de vidro e bordas brilhantes */
        .item {
            width: 120px;
            height: 120px;
            background: linear-gradient(145deg, var(--cor-item-topo), var(--cor-item-base));
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            border: 2px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s ease; /* Transição suave para tudo */
            position: relative;
        }

        .item span {
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        /* HOVER: O pulsar agora com Z-Index para não ficar atrás de ninguém */
        .item:hover {
            animation: pulsar 0.8s infinite;
            z-index: 99;
            border-color: #fff;
            filter: brightness(1.2);
        }

        @keyframes pulsar {
            0% { transform: scale(1); }
            50% { transform: scale(1.15); }
            100% { transform: scale(1); }
        }

        /* NOVO: Badge de "Protegido" para o Caio */
        .protegido::after {
            content: "🔒";
            position: absolute;
            top: -10px;
            right: -10px;
            background: white;
            border-radius: 50%;
            padding: 5px;
            font-size: 12px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.3);
        }

        /* RODAPÉ DE TENTATIVAS */
        #status {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0,0,0,0.7);
            color: white;
            padding: 10px 20px;
            border-radius: 30px;
            font-size: 14px;
            display: none; /* Só aparece quando erra */
        }
    </style>
</head>
<body>

    <div class="container">
        <a href="URL_DA_MARIA"><div class="item"><span>Maria</span></div></a>
        <a href="URL_DA_DUDA"><div class="item"><span>Duda</span></div></a>
        <a href="URL_DO_DAVI"><div class="item"><span>Davi</span></div></a>
        
        <a href="javascript:void(0)" onclick="pedirSenha()">
            <div class="item protegido" style="background: linear-gradient(145deg, #ffeb3b, #000);">
                <span>Caio</span>
            </div>
        </a>

        <a href="URL_DO_GABRIEL"><div class="item"><span>Gabriel</span></div></a>
        <a href="URL_DA_GIULIA"><div class="item"><span>Giulia</span></div></a>
        <a href="URL_DO_IAGO"><div class="item"><span>Iago</span></div></a>
    </div>

    <div id="status">Tentativas: <span id="num-tentativas">0</span></div>

    <script>
        var tentativas = 0;

        function pedirSenha() {
            var senha = prompt("A senha é o número de seguidores dele. E aí, sabe?");
            
            // Elemento da barra de status
            var barraStatus = document.getElementById("status");
            var txtTentativas = document.getElementById("num-tentativas");

            if (senha === "1085") {
                alert("🎯 Na mosca! Abrindo a relíquia...");
                window.location.href = "https://github.com/user-attachments/assets/60343b96-915c-4177-bde8-2f5e2082c5f8";
            } else {
                tentativas++;
                
                // Mostrar barra de tentativas
                barraStatus.style.display = "block";
                txtTentativas.innerText = tentativas;

                if (tentativas >= 3) {
                    alert("🚨 DICA SUPREMA: Tá lá no perfil do Instagram dele, 4 dígitos!");
                } else {
                    alert("❌ ERROU! Tentativa " + tentativas + " de 3 para liberar a dica.");
                }
            }
        }
    </script>

</body>
</html>
