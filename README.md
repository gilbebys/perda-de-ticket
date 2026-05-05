<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registro de Perda de Ticket - Auto Park</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin: 0; padding: 10px; background: #e9ecef; color: #333; }
        .container { background: #fff; max-width: 800px; margin: auto; padding: 25px; border: 2px solid #000; box-shadow: 0 0 10px rgba(0,0,0,0.1); }
        .header { text-align: center; border-bottom: 2px solid #000; margin-bottom: 20px; padding-bottom: 10px; }
        .header h1 { margin: 0; font-size: 20px; text-transform: uppercase; }
        .row { display: flex; flex-wrap: wrap; border: 1px solid #000; margin-bottom: -1px; }
        .cell { flex: 1; border: 1px solid #000; padding: 10px; min-width: 150px; }
        .label { font-size: 11px; font-weight: bold; color: #666; display: block; text-transform: uppercase; margin-bottom: 4px; }
        input { border: none; width: 100%; font-size: 15px; outline: none; background: #fdfdfd; font-weight: 500; }
        .section-title { background: #343a40; color: #fff; font-weight: bold; padding: 8px; border: 1px solid #000; text-transform: uppercase; margin-top: 15px; font-size: 13px; }
        
        /* Estilo das Assinaturas */
        .sig-container { display: flex; flex-wrap: wrap; gap: 20px; margin-top: 25px; }
        .sig-box { flex: 1; min-width: 280px; text-align: center; }
        canvas { border: 1px dashed #000; background: #fff; width: 100%; height: 140px; touch-action: none; cursor: crosshair; }
        
        .no-print { background: #fff3cd; padding: 15px; margin-bottom: 20px; text-align: center; border: 1px solid #ffeeba; border-radius: 5px; font-weight: bold; }
        .btn-clear { padding: 8px 15px; background: #dc3545; color: white; border: none; border-radius: 4px; cursor: pointer; margin-top: 8px; font-size: 12px; }
        
        @media print { 
            .no-print, .btn-clear { display: none; } 
            body { background: #fff; padding: 0; } 
            .container { box-shadow: none; border: 2px solid #000; }
            canvas { border: none !important; border-bottom: 1px solid #000 !important; }
        }
    </style>
</head>
<body>

    <div class="no-print">
        MODO DE OPERAÇÃO: Preencha os campos -> Peça as assinaturas na tela -> Clique Ctrl+P (ou imprimir) -> Salvar como PDF.
    </div>

    <div class="container">
        <div class="header">
            <h1>REGISTRO DE PERDA DE TICKET</h1>
            <p style="margin: 5px 0;"><strong>AUTO PARK - GV SHOPPING</strong><br>CNPJ: 02.104.236/0200-48</p>
        </div>

        <div class="row">
            <div class="cell"><span class="label">DATA</span><input type="text" value="02/05/2026"></div>
            <div class="cell"><span class="label">ENTRADA</span><input type="text" value="14:52"></div>
            <div class="cell"><span class="label">SAÍDA</span><input type="text" value="21:01"></div>
            <div class="cell"><span class="label">VALOR PAGO R$</span><input type="text" value="7,50"></div>
        </div>

        <div class="section-title">Informações do Veículo</div>
        <div class="row">
            <div class="cell" style="flex: 2;"><span class="label">MODELO / MARCA</span><input type="text" value="FIAT / PALIO WK ADVENTURE"></div>
            <div class="cell"><span class="label">PLACA</span><input type="text" value="GXO-6267"></div>
        </div>
        <div class="row">
            <div class="cell"><span class="label">COR</span><input type="text" value="VERDE"></div>
            <div class="cell"><span class="label">ANO</span><input type="text" value="2002"></div>
            <div class="cell"><span class="label">RENAVAM</span><input type="text" value="00786707178"></div>
        </div>

        <div class="section-title">Identificação do Usuário / Condutor</div>
        <div class="row">
            <div class="cell" style="flex: 2;"><span class="label">NOME COMPLETO</span><input type="text" value="DANIELLY CRISTINA P. PERASSINI"></div>
            <div class="cell"><span class="label">CPF</span><input type="text" value="119.928.956-60"></div>
        </div>
        <div class="row">
            <div class="cell"><span class="label">RG</span><input type="text" value="MG 13.638.909"></div>
            <div class="cell"><span class="label">TELEFONE</span><input type="text" value="(33) 99222-8775"></div>
            <div class="cell"><span class="label">CNH</span><input type="text" placeholder="Número da CNH"></div>
        </div>

        <div class="section-title">Assinaturas Digitais</div>
        <div class="sig-container">
            <div class="sig-box">
                <span class="label">ASSINATURA DO CLIENTE / CONDUTOR</span>
                <canvas id="sig-cliente"></canvas>
                <button type="button" class="btn-clear" onclick="clearSig('sig-cliente')">Limpar Assinatura</button>
            </div>
            
            <div class="sig-box">
                <span class="label">ASSINATURA RESPONSÁVEL (AUTO PARK)</span>
                <canvas id="sig-responsavel"></canvas>
                <button type="button" class="btn-clear" onclick="clearSig('sig-responsavel')">Limpar Assinatura</button>
            </div>
        </div>

        <div style="margin-top: 30px; font-size: 10px; text-align: justify; border-top: 1px solid #eee; pt: 10px; color: #777;">
            O cliente declara a perda do ticket original e assume a responsabilidade pela retirada do veículo acima identificado. Os dados coletados estão protegidos pela LGPD e serão utilizados exclusivamente para fins de segurança e controle de pátio.
        </div>
    </div>

    <script>
        function setupCanvas(id) {
            const canvas = document.getElementById(id);
            const ctx = canvas.getContext('2d');
            let drawing = false;

            function resize() {
                const ratio = Math.max(window.devicePixelRatio || 1, 1);
                canvas.width = canvas.offsetWidth * ratio;
                canvas.height = canvas.offsetHeight * ratio;
                ctx.scale(ratio, ratio);
                ctx.lineWidth = 2;
                ctx.lineCap = 'round';
                ctx.strokeStyle = '#000';
            }

            window.addEventListener('resize', resize);
            resize();

            function getPos(e) {
                const rect = canvas.getBoundingClientRect();
                const clientX = e.touches ? e.touches[0].clientX : e.clientX;
                const clientY = e.touches ? e.touches[0].clientY : e.clientY;
                return { x: clientX - rect.left, y: clientY - rect.top };
            }

            function start(e) { drawing = true; draw(e); }
            function end() { drawing = false; ctx.beginPath(); }
            function draw(e) {
                if (!drawing) return;
                e.preventDefault();
                const pos = getPos(e);
                ctx.lineTo(pos.x, pos.y);
                ctx.stroke();
                ctx.beginPath();
                ctx.moveTo(pos.x, pos.y);
            }

            canvas.addEventListener('mousedown', start);
            canvas.addEventListener('touchstart', start);
            window.addEventListener('mouseup', end);
            window.addEventListener('touchend', end);
            canvas.addEventListener('mousemove', draw);
            canvas.addEventListener('touchmove', draw);
        }

        setupCanvas('sig-cliente');
        setupCanvas('sig-responsavel');

        function clearSig(id) {
            const canvas = document.getElementById(id);
            const ctx = canvas.getContext('2d');
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>
</body>
</html>
