<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quiz de Infectologia</title>
    <style>
        /* Estilos CSS para um visual atraente */
        body {
            font-family: 'Arial', sans-serif;
            background-color: #e0f2f7; /* Azul claro suave */
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: flex-start; /* Alinha no topo para melhor visualização de rolagem */
            min-height: 100vh;
            color: #333;
        }

        .quiz-container {
            background-color: #ffffff;
            border-radius: 12px;
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
            padding: 30px;
            max-width: 700px;
            width: 100%;
            margin-top: 20px;
            box-sizing: border-box; /* Garante que padding não adicione largura */
        }

        .question-card {
            margin-bottom: 30px;
            padding: 20px;
            border: 1px solid #c0d9e4;
            border-radius: 8px;
            background-color: #f8fcff; /* Fundo mais claro para o card da questão */
        }

        .question-card h3 {
            color: #007bff; /* Azul vibrante para o título da questão */
            font-size: 1.4em;
            margin-top: 0;
            margin-bottom: 15px;
            line-height: 1.4;
        }

        .options-list {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .options-list li {
            margin-bottom: 10px;
        }

        .option-button {
            display: block;
            width: 100%;
            padding: 12px 15px;
            background-color: #6a5acd; /* Roxo médio */
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 1.1em;
            text-align: left;
            cursor: pointer;
            transition: background-color 0.3s ease, transform 0.2s ease;
        }

        .option-button:hover {
            background-color: #483d8b; /* Roxo mais escuro no hover */
            transform: translateY(-2px);
        }

        .option-button:active {
            transform: translateY(0);
        }

        /* Estilo para a resposta correta (visível via JS após a seleção) */
        .option-button.correct {
            background-color: #28a745; /* Verde para correto */
        }

        /* Estilo para a resposta errada (visível via JS após a seleção) */
        .option-button.incorrect {
            background-color: #dc3545; /* Vermelho para incorreto */
        }

        .submit-button {
            display: block;
            width: 100%;
            padding: 15px 20px;
            background-color: #007bff; /* Azul para o botão de enviar */
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1.2em;
            cursor: pointer;
            margin-top: 30px;
            transition: background-color 0.3s ease, transform 0.2s ease;
        }

        .submit-button:hover {
            background-color: #0056b3;
            transform: translateY(-2px);
        }

        .submit-button:active {
            transform: translateY(0);
        }

        /* Responsividade para telas menores */
        @media (max-width: 768px) {
            body {
                padding: 10px;
            }
            .quiz-container {
                padding: 20px;
                margin-top: 10px;
            }
            .question-card h3 {
                font-size: 1.2em;
            }
            .option-button {
                font-size: 1em;
                padding: 10px;
            }
            .submit-button {
                font-size: 1.1em;
                padding: 12px 15px;
            }
        }
    </style>
</head>
<body>
    <div class="quiz-container">
        <div class="question-card" id="question-1">
            <h3>Qual a principal via de transmissão do HPV?</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="1" data-answer="A">A) Contato sanguíneo.</button></li>
                <li><button class="option-button" data-question="1" data-answer="B">B) Contato sexual pele a pele.</button></li>
                <li><button class="option-button" data-question="1" data-answer="C">C) Gotículas respiratórias.</button></li>
                <li><button class="option-button" data-question="1" data-answer="D">D) Alimentos ou água.</button></li>
            </ul>
        </div>

        <div class="question-card" id="question-2">
            <h3>Sobre os tipos de HPV, qual a afirmação correta?</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="2" data-answer="A">A) Tipos 16 e 18 são de baixo risco.</button></li>
                <li><button class="option-button" data-question="2" data-answer="B">B) Tipos 6 e 11 são de baixo risco; 16 e 18 são de alto risco.</button></li>
                <li><button class="option-button" data-question="2" data-answer="C">C) Todos os genótipos têm o mesmo risco.</button></li>
                <li><button class="option-button" data-question="2" data-answer="D">D) A classificação é por anticorpos, não DNA.</button></li>
            </ul>
        </div>

        <div class="question-card" id="question-3">
            <h3>Análise sobre HPV:<br>I. Evade o sistema imune por infecção localizada e baixa expressão viral.<br>II. Maioria é eliminada por resposta imune humoral.<br>III. Persistência viral (10-20%) causa lesões.<br>Quais estão corretas?</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="3" data-answer="A">A) I e II.</button></li>
                <li><button class="option-button" data-question="3" data-answer="B">B) I e III.</button></li>
                <li><button class="option-button" data-question="3" data-answer="C">C) Apenas II.</button></li>
                <li><button class="option-button" data-question="3" data-answer="D">D) Todas.</button></li>
            </ul>
        </div>

        <div class="question-card" id="question-4">
            <h3>Qual característica define a fase ictérica da Hepatite A?</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="4" data-answer="A">A) Sintomas gripais.</button></li>
                <li><button class="option-button" data-question="4" data-answer="B">B) Início da icterícia.</button></li>
                <li><button class="option-button" data-question="4" data-answer="C">C) Período de recuperação.</button></li>
                <li><button class="option-button" data-question="4" data-answer="D">D) Sem sintomas.</button></li>
            </ul>
        </div>

        <div class="question-card" id="question-5">
            <h3>Sobre Hepatite B: Qual afirmação sobre transmissão e cronificação é correta?</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="5" data-answer="A">A) Transmissão só por transfusão.</button></li>
                <li><button class="option-button" data-question="5" data-answer="B">B) Transmissão sexual, vertical, por material; alta cronificação em recém-nascidos.</button></li>
                <li><button class="option-button" data-question="5" data-answer="C">C) Maioria dos adultos cronifica (70-90%).</button></li>
                <li><button class="option-button" data-question="5" data-answer="D">D) Transmissibilidade só nos sintomas agudos.</button></li>
            </ul>
        </div>

        <div class="question-card" id="question-6">
            <h3>Análise sobre Hepatite C:<br>I. Vírus RNA, cronificação em 70-85% dos casos.<br>II. Transmissão por sangue/material; sem vacina.<br>III. Tratamento oral para eliminar RNA viral (8-12 semanas).<br>Quais estão corretas?</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="6" data-answer="A">A) Apenas I.</button></li>
                <li><button class="option-button" data-question="6" data-answer="B">B) Apenas I e II.</button></li>
                <li><button class="option-button" data-question="6" data-answer="C">C) Todas.</button></li>
                <li><button class="option-button" data-question="6" data-answer="D">D) Apenas III.</button></li>
            </ul>
        </div>

        <div class="question-card" id="question-7">
            <h3>Quais sinais iniciais indicam sepse?</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="7" data-answer="A">A) Temperatura normal, FC 70 bpm, FR 16 rpm.</button></li>
                <li><button class="option-button" data-question="7" data-answer="B">B) Febre >38°C ou hipotermia <36°C, taquicardia >90 bpm, taquipneia >20 rpm.</button></li>
                <li><button class="option-button" data-question="7" data-answer="C">C) PAS >120 mmHg, débito urinário elevado.</button></li>
                <li><button class="option-button" data-question="7" data-answer="D">D) Apenas dor localizada.</button></li>
            </ul>
        </div>

        <div class="question-card" id="question-8">
            <h3>Comparação das manifestações da gonorreia em homens e mulheres:</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="8" data-answer="A">A) Homens assintomáticos; mulheres com corrimento uretral purulento.</button></li>
                <li><button class="option-button" data-question="8" data-answer="B">B) Ambos com dor pélvica crônica inicial.</button></li>
                <li><button class="option-button" data-question="8" data-answer="C">C) Homens com corrimento uretral/disúria; 70% das mulheres assintomáticas; infertilidade possível em ambos.</button></li>
                <li><button class="option-button" data-question="8" data-answer="D">D) Complicações só incluem oftalmia neonatal.</button></li>
            </ul>
        </div>

        <div class="question-card" id="question-9">
            <h3>Análise sobre Clamídia:<br>I. Bactéria intracelular obrigatória, sem ATP.<br>II. Transmissão sexual/vertical; fômites comuns.<br>III. Complicações em mulheres (DIP, infertilidade); em homens (epididimite); aumenta risco HIV.<br>Quais estão corretas?</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="9" data-answer="A">A) I e II.</button></li>
                <li><button class="option-button" data-question="9" data-answer="B">B) I e III.</button></li>
                <li><button class="option-button" data-question="9" data-answer="C">C) Apenas II.</button></li>
                <li><button class="option-button" data-question="9" data_answer="D">D) Todas.</button></li>
            </ul>
        </div>

        <div class="question-card" id="question-10">
            <h3>Sobre o ataque do HIV ao sistema imunológico e infecção aguda:</h3>
            <ul class="options-list">
                <li><button class="option-button" data-question="10" data-answer="A">A) Ataca linfócitos B; infecção aguda assintomática.</button></li>
                <li><button class="option-button" data-question="10" data-answer="B">B) Liga-se a CD8; causa infecções oportunistas agudas.</button></li>
                <li><button class="option-button" data-question="10" data-answer="C">C) Infecta linfócitos T CD4; SRA nas primeiras semanas com febre, adenopatia, faringite, exantema.</button></li>
                <li><button class="option-button" data-question="10" data-answer="D">D) Janela imunológica muito curta; diagnóstico imediato.</button></li>
            </ul>
        </div>

        <button class="submit-button" id="submit-quiz">Finalizar Quiz</button>

        <div id="results" style="display: none; text-align: center; margin-top: 30px; padding: 20px; background-color: #e6ffe6; border-radius: 8px; box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);">
            <h2 style="color: #28a745;">Resultado Final!</h2>
            <p id="score-display" style="font-size: 1.5em; font-weight: bold; color: #333;">Você acertou X de Y questões!</p>
            <p id="motivational-phrase" style="font-style: italic; color: #555;">Excelente desempenho! O conhecimento que você constrói hoje é a base para o seu futuro!</p>
            <button class="submit-button" onclick="location.reload()">Recomeçar Quiz</button>
        </div>
    </div>

    <script>
        // Array com as respostas corretas para cada questão (chave: id da questão, valor: letra da resposta correta)
        const correctAnswers = {
            '1': 'B',
            '2': 'B',
            '3': 'B',
            '4': 'B',
            '5': 'B',
            '6': 'C',
            '7': 'B',
            '8': 'C',
            '9': 'B',
            '10': 'C'
        };

        let currentQuestionIndex = 0;
        let score = 0;
        const questions = Array.from(document.querySelectorAll('.question-card'));
        let shuffledQuestions = [];

        // Função para embaralhar as questões
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]]; // Troca elementos
            }
            return array;
        }

        // Função para exibir uma questão específica
        function showQuestion(index) {
            questions.forEach(q => q.style.display = 'none'); // Esconde todas
            shuffledQuestions[index].style.display = 'block'; // Mostra a questão atual
        }

        // Função para inicializar o quiz
        function startQuiz() {
            shuffledQuestions = shuffleArray([...questions]); // Embaralha as questões
            currentQuestionIndex = 0;
            score = 0;
            document.getElementById('results').style.display = 'none';
            document.getElementById('submit-quiz').style.display = 'block';
            showQuestion(currentQuestionIndex);
            resetButtons(); // Garante que os botões não estejam com cores de feedback
        }

        // Função para resetar os botões de opção (remover cores de feedback)
        function resetButtons() {
            document.querySelectorAll('.option-button').forEach(button => {
                button.classList.remove('correct', 'incorrect');
                button.disabled = false; // Habilita todos os botões
            });
        }

        // Adiciona evento de clique para os botões de opção
        document.querySelectorAll('.option-button').forEach(button => {
            button.addEventListener('click', function() {
                const questionId = this.dataset.question;
                const selectedAnswer = this.dataset.answer;
                const correctAnswer = correctAnswers[questionId];

                // Desabilita todos os botões da questão atual para evitar múltiplos cliques
                this.parentElement.parentElement.querySelectorAll('.option-button').forEach(btn => btn.disabled = true);

                if (selectedAnswer === correctAnswer) {
                    this.classList.add('correct');
                    score += 0.20; // Adiciona pontuação
                    // Avança para a próxima questão após um pequeno atraso
                    setTimeout(() => {
                        currentQuestionIndex++;
                        if (currentQuestionIndex < shuffledQuestions.length) {
                            resetButtons(); // Reseta botões para a próxima questão
                            showQuestion(currentQuestionIndex);
                        } else {
                            // Quiz finalizado
                            displayResults();
                        }
                    }, 1000); // Espera 1 segundo antes de ir para a próxima
                } else {
                    this.classList.add('incorrect');
                    // Voltar para a mesma questão se errar (já estamos nela)
                    // Não avançamos currentQuestionIndex aqui
                    // Apenas resetamos os botões para permitir nova tentativa
                    setTimeout(() => {
                        alert('Resposta incorreta! Tente novamente.');
                        resetButtons(); // Reseta botões para a mesma questão
                    }, 1000); // Espera 1 segundo e reseta
                }
            });
        });

        // Função para exibir os resultados finais
        function displayResults() {
            document.getElementById('submit-quiz').style.display = 'none'; // Esconde o botão de finalizar
            questions.forEach(q => q.style.display = 'none'); // Esconde todas as questões
            document.getElementById('score-display').textContent = `Você acertou ${score.toFixed(2)} pontos de ${questions.length * 0.20} pontos!`;
            // Você pode personalizar a frase motivacional aqui
            document.getElementById('motivational-phrase').textContent = "Parabéns pela sua dedicação! Sua persistência te levará ao sucesso!";
            document.getElementById('results').style.display = 'block';
        }

        // Evento para o botão Finalizar Quiz (só aparece no final da sequência de questões)
        // Por padrão, o quiz avança automaticamente. Este botão pode ser para casos onde a navegação é manual ou para confirmar o fim.
        // Para este cenário de "voltar para o início da questão se errar", o botão "Finalizar Quiz" será mais um "Recomeçar Quiz" ou aparecerá apenas ao final.
        document.getElementById('submit-quiz').addEventListener('click', function() {
            // Se o quiz já chegou ao final, o botão Finalizar Quiz se torna Recomeçar Quiz
            if (currentQuestionIndex >= shuffledQuestions.length) {
                 displayResults();
            } else {
                // Caso o usuário clique em finalizar antes do tempo
                alert("Você ainda não completou todas as questões!");
            }
        });


        // Inicia o quiz ao carregar a página
        startQuiz();
    </script>
</body>
</html>
