# Copaanimemaster
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Copa Animaster</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Bangers&display=swap');
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap');

        body {
            font-family: 'Roboto', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #0d1a26;
            background-image: url('data:image/svg+xml,%3Csvg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg"%3E%3Cg fill="%232c3e50" opacity="0.4"%3E%3Cpath d="M50 0L60 10L50 20L40 10L50 0zM0 50L10 60L20 50L10 40L0 50zM100 50L90 60L80 50L90 40L100 50zM50 100L60 90L50 80L40 90L50 100zM25 25L30 30L25 35L20 30L25 25zM75 25L80 30L75 35L70 30L75 25zM25 75L30 80L25 85L20 80L25 75zM75 75L80 80L75 85L70 80L75 75z"%3E%3C/path%3E%3C/g%3E%3C/svg%3E');
            color: #ecf0f1;
            margin: 0;
            position: relative;
        }

        #quiz-container {
            border: 4px solid #f39c12;
            padding: 40px;
            background: rgba(44, 62, 80, 0.95);
            box-shadow: 0 10px 20px rgba(0,0,0,0.5);
            border-radius: 15px;
            text-align: center;
            width: 90%;
            max-width: 700px;
            z-index: 10;
            position: relative;
        }
        
        #editor-mode-screen {
            max-height: 80vh; /* Permite rolagem dentro da tela do editor */
            overflow-y: auto;
            padding-bottom: 70px; /* Espaço para o botão flutuante */
        }
        
        /* NOVO: Botão de saída flutuante */
        #floatingExitButton {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 100;
            background-color: #e74c3c;
            color: white;
            padding: 15px 30px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1.2em;
            font-weight: bold;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.5);
            transition: background-color 0.3s ease, transform 0.2s ease;
        }
        
        #floatingExitButton:hover {
            background-color: #c0392b;
            transform: scale(1.05);
        }
        
        /* NOVO: Botão de saída simples (backup) */
        #simpleExitLink {
            margin-top: 20px;
            display: inline-block;
            color: #3498db;
            text-decoration: underline;
            font-size: 1.1em;
            cursor: pointer;
        }

        /* Removido o botão antigo para evitar duplicidade */

        h2 {
            font-family: 'Bangers', cursive;
            font-size: 3em;
            color: #e74c3c;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.7);
            margin-bottom: 20px;
        }

        canvas {
            border: 3px solid #3498db;
            background-color: #fff;
            display: block;
            margin: 20px auto;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }

        .input-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 10px;
            font-size: 1.2em;
            color: #bdc3c7;
        }

        input[type="text"], input[type="password"] {
            padding: 12px 20px;
            border: none;
            border-radius: 8px;
            width: 80%;
            max-width: 350px;
            font-size: 1em;
            background-color: #ecf0f1;
            color: #2c3e50;
            outline: none;
        }
        
        input.editor-input {
            width: calc(100% - 40px);
            margin-bottom: 10px;
        }

        button {
            background-color: #e67e22;
            color: white;
            padding: 15px 30px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1.2em;
            transition: background-color 0.3s ease, transform 0.2s ease;
            margin: 8px;
        }
        
        button.save-btn {
            background-color: #2ecc71;
        }
        
        button.save-btn:hover {
            background-color: #27ae60;
        }

        button:hover {
            background-color: #d35400;
            transform: translateY(-2px);
        }

        #editor-scores ul, #questions-list ul {
            list-style-type: none;
            padding: 0;
            margin: 0;
        }

        #editor-scores li, #questions-list li {
            background: #2c3e50;
            border-left: 5px solid #3498db;
            padding: 15px;
            margin-bottom: 10px;
            border-radius: 5px;
            font-size: 1.1em;
            display: flex;
            justify-content: space-between;
            align-items: center;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        #editor-scores li:hover, #questions-list li:hover {
            background-color: #34495e;
        }

        #editor-scores, #questions-list {
            max-height: 350px;
            overflow-y: auto;
            padding-right: 15px;
        }
        
        #editor-mode-screen h3, #editor-mode-screen h4 {
            color: #3498db;
            margin-top: 25px;
            font-family: 'Bangers', cursive;
        }

        .participant-name-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-grow: 1;
        }

        .delete-btn {
            background-color: #e74c3c;
            color: white;
            border: none;
            padding: 5px 10px;
            cursor: pointer;
            border-radius: 5px;
            font-size: 0.9em;
            margin-left: 10px;
        }

        .delete-btn:hover {
            background-color: #c0392b;
        }

        .details-container {
            margin-top: 10px;
            text-align: left;
            border-top: 1px solid #3498db;
            padding-top: 10px;
            display: none;
        }
        
        .details-container p {
            margin: 5px 0;
        }
        
        .details-container .correct-answer {
            color: #2ecc71;
            font-weight: bold;
        }
        
        .details-container .wrong-answer {
            color: #e74c3c;
            font-weight: bold;
        }

        .hidden {
            display: none;
        }
    </style>
</head>
<body>

<div id="quiz-container">
    <h2>Copa Animaster</h2>

    <div id="start-screen">
        <div class="input-group">
            <label for="playerName">Insira seu nome para começar sua jornada!</label>
            <input type="text" id="playerName" placeholder="Seu nome de Herói...">
        </div>
        <button id="startButton">Começar Quiz</button>
        <button id="editorButton">Modo Editor</button>
    </div>

    <div id="editor-login-screen" class="hidden">
        <p id="editor-message">Insira a senha do modo editor.</p>
        <div class="input-group">
            <label for="editorPassword">Senha Secreta:</label>
            <input type="password" id="editorPassword" placeholder="****">
        </div>
        <button id="loginButton">Entrar</button>
        <button id="backToStart">Voltar</button>
    </div>

    <div id="editor-mode-screen" class="hidden">
        <h3>Modo Editor</h3>
        
        <div id="questions-management-section">
            <h4>Gerenciar Perguntas</h4>
            <div id="add-question-form">
                <input type="text" id="newQuestionText" class="editor-input" placeholder="Nova pergunta...">
                <input type="text" id="option1" class="editor-input" placeholder="Opção 1">
                <input type="text" id="option2" class="editor-input" placeholder="Opção 2">
                <input type="text" id="option3" class="editor-input" placeholder="Opção 3">
                <input type="text" id="option4" class="editor-input" placeholder="Opção 4">
                <label for="correctAnswer">Resposta Correta:</label>
                <select id="correctAnswer" class="editor-input">
                    <option value="1">Opção 1</option>
                    <option value="2">Opção 2</option>
                    <option value="3">Opção 3</option>
                    <option value="4">Opção 4</option>
                </select>
                <button id="addQuestionButton">Adicionar Pergunta</button>
            </div>
            <div id="questions-list"></div>
            <button id="saveQuestionsButton" class="save-btn">Salvar Alterações</button>
            <a href="#" id="simpleExitLink">Sair Sem Salvar</a>
        </div>
        
        <div id="scores-section">
            <h4>Pontuações dos Participantes</h4>
            <div id="editor-scores"></div>
        </div>

    </div>
    
    <button id="floatingExitButton" class="hidden">Sair e Salvar</button>

    <canvas id="quizCanvas" width="700" height="500" class="hidden"></canvas>

    <div id="end-screen" class="hidden">
        <h3 id="end-message"></h3>
        <button id="restartButton">Jogar Novamente</button>
    </div>

    <script>
        const canvas = document.getElementById('quizCanvas');
        const ctx = canvas.getContext('2d');
        const startScreen = document.getElementById('start-screen');
        const editorLoginScreen = document.getElementById('editor-login-screen');
        const editorModeScreen = document.getElementById('editor-mode-screen');
        const endScreen = document.getElementById('end-screen');
        const startButton = document.getElementById('startButton');
        const editorButton = document.getElementById('editorButton');
        const editorPasswordInput = document.getElementById('editorPassword');
        const loginButton = document.getElementById('loginButton');
        const backToStartButton = document.getElementById('backToStart');
        const floatingExitButton = document.getElementById('floatingExitButton');
        const simpleExitLink = document.getElementById('simpleExitLink');
        const restartButton = document.getElementById('restartButton');
        
        const addQuestionButton = document.getElementById('addQuestionButton');
        const saveQuestionsButton = document.getElementById('saveQuestionsButton');
        const newQuestionText = document.getElementById('newQuestionText');
        const option1 = document.getElementById('option1');
        const option2 = document.getElementById('option2');
        const option3 = document.getElementById('option3');
        const option4 = document.getElementById('option4');
        const correctAnswerSelect = document.getElementById('correctAnswer');
        
        let playerName = '';
        let currentQuestionIndex = 0;
        let score = 0;
        let userAnswers = [];
        let quizActive = false;
        let canAnswer = false;
        let countdownTimer = null;
        let responseTimer = null;
        let questionsToAsk = [];

        const EDITOR_PASSWORD = "1215";

        // Funções para gerenciar o localStorage
        function getScores() {
            try {
                const data = localStorage.getItem('animaster_scores');
                return data ? JSON.parse(data) : {};
            } catch (e) {
                console.error("Erro ao ler dados do localStorage:", e);
                localStorage.clear();
                return {};
            }
        }

        function saveScore(name, score, answers, timestamp) {
            const scores = getScores();
            scores[name] = { score: score, timestamp: timestamp, answers: answers };
            localStorage.setItem('animaster_scores', JSON.stringify(scores));
        }

        function playerNameExists(name) {
            const scores = getScores();
            return scores.hasOwnProperty(name);
        }

        function deleteParticipant(name) {
            const scores = getScores();
            delete scores[name];
            localStorage.setItem('animaster_scores', JSON.stringify(scores));
            showEditorScores();
        }

        // --- Funções para Gerenciar Perguntas ---
        function getQuestions() {
            const defaultQuestions = [
                { 
                    question: "Bleach: Qual é o nome do personagem com a letra 'Z' e o título 'The Zombie'?", 
                    options: ["Meninas McAllon", "Giselle Gewelle", "Bambietta Basterbine", "Candice Catnipp"], 
                    answer: "Giselle Gewelle" 
                },
                { 
                    question: "Kimetsu no Yaiba: Em que posição está a Maré Impactante na sequência das Formas da Água?", 
                    options: ["2ª Forma", "4ª Forma", "8ª Forma", "Nenhuma das alternativas"], 
                    answer: "4ª Forma" 
                },
                { 
                    question: "O Pokémon lendário que aparece no 1º episódio de Pokémon era de qual geração?", 
                    options: ["1ª Geração", "2ª Geração", "4ª Geração", "5ª Geração"], 
                    answer: "2ª Geração" 
                },
                { 
                    question: "Naruto: Quem era o Jinchūriki de Isobu?", 
                    options: ["Rōshi", "Han", "Yagura", "Utakata"], 
                    answer: "Yagura" 
                },
                { 
                    question: "Dragon Ball Super: Qual desses personagens é do Nono Universo?", 
                    options: ["Sorrel", "Caulifla", "Lubalt", "Paparoni"], 
                    answer: "Sorrel" 
                }
            ];
            
            try {
                const data = localStorage.getItem('animaster_questions');
                return data ? JSON.parse(data) : defaultQuestions;
            } catch (e) {
                console.error("Erro ao ler perguntas do localStorage:", e);
                return defaultQuestions;
            }
        }

        function saveQuestions(questionsArray) {
            localStorage.setItem('animaster_questions', JSON.stringify(questionsArray));
            alert("Perguntas salvas com sucesso!");
        }

        function addQuestion() {
            if (!newQuestionText.value.trim() || !option1.value.trim() || !option2.value.trim() || !option3.value.trim() || !option4.value.trim()) {
                alert('Por favor, preencha todos os campos.');
                return;
            }
            
            const options = [option1.value.trim(), option2.value.trim(), option3.value.trim(), option4.value.trim()];
            const answer = options[parseInt(correctAnswerSelect.value) - 1];
            
            const newQuestion = {
                question: newQuestionText.value.trim(),
                options: options,
                answer: answer
            };
            
            let currentQuestions = getQuestions();
            currentQuestions.push(newQuestion);
            localStorage.setItem('animaster_questions', JSON.stringify(currentQuestions));
            
            document.getElementById('add-question-form').reset();
            showQuestionsList();
            alert("Pergunta adicionada com sucesso!");
        }

        function deleteQuestion(index) {
            let currentQuestions = getQuestions();
            if (confirm(`Tem certeza que deseja excluir a pergunta "${currentQuestions[index].question}"?`)) {
                currentQuestions.splice(index, 1);
                localStorage.setItem('animaster_questions', JSON.stringify(currentQuestions));
                showQuestionsList();
            }
        }
        
        function showQuestionsList() {
            const questionsList = document.getElementById('questions-list');
            const currentQuestions = getQuestions();
            
            questionsList.innerHTML = '<h4>Perguntas Atuais:</h4><ul></ul>';
            const ul = questionsList.querySelector('ul');
            
            if (currentQuestions.length === 0) {
                ul.innerHTML = '<li>Nenhuma pergunta adicionada ainda.</li>';
            } else {
                currentQuestions.forEach((q, index) => {
                    const li = document.createElement('li');
                    li.innerHTML = `<span>${q.question}</span><button class="delete-btn" onclick="deleteQuestion(${index})">Excluir</button>`;
                    ul.appendChild(li);
                });
            }
        }

        // Lógica do Quiz
        function startQuiz() {
            const playerNameInput = document.getElementById('playerName');
            playerName = playerNameInput.value.trim();

            if (playerName === '') {
                alert("Por favor, insira seu nome para começar.");
                return;
            }
            if (playerNameExists(playerName)) {
                alert(`O nome "${playerName}" já está em uso. Por favor, insira um nome diferente ou acesse o Modo Editor.`);
                return;
            }

            questionsToAsk = getQuestions();
            
            if (questionsToAsk.length === 0) {
                alert("Não há perguntas cadastradas. Por favor, adicione perguntas no Modo Editor.");
                return;
            }

            currentQuestionIndex = 0;
            score = 0;
            userAnswers = [];
            quizActive = true;
            showQuizCanvas();
            nextQuestion();
        }

        function nextQuestion() {
            if (currentQuestionIndex >= questionsToAsk.length) {
                endQuiz();
                return;
            }

            canAnswer = false;
            clearTimeout(countdownTimer);
            clearTimeout(responseTimer);

            drawCountdown(5, () => {
                canAnswer = true;
                drawQuestion();
                responseTimer = setTimeout(() => {
                    userAnswers.push({
                        question: questionsToAsk[currentQuestionIndex].question,
                        user_answer: 'Nenhuma resposta',
                        correct_answer: questionsToAsk[currentQuestionIndex].answer
                    });
                    currentQuestionIndex++;
                    nextQuestion();
                }, 10000);
            });
        }

        function drawCountdown(time, callback) {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = "#34495e";
            ctx.font = "48px 'Bangers', cursive";
            ctx.textAlign = "center";
            ctx.fillText(`Próxima Batalha em...`, canvas.width / 2, canvas.height / 2 - 40);
            ctx.fillText(time, canvas.width / 2, canvas.height / 2 + 20);

            if (time > 0) {
                countdownTimer = setTimeout(() => drawCountdown(time - 1, callback), 1000);
            } else {
                callback();
            }
        }

        function wrapText(context, text, x, y, maxWidth, lineHeight) {
            const words = text.split(' ');
            let line = '';
            const lines = [];
            let lineCount = 0;

            for(let n = 0; n < words.length; n++) {
                const testLine = line + words[n] + ' ';
                const metrics = context.measureText(testLine);
                const testWidth = metrics.width;
                if (testWidth > maxWidth && n > 0) {
                    lines.push(line);
                    line = words[n] + ' ';
                } else {
                    line = testLine;
                }
            }
            lines.push(line);

            lines.forEach((l, i) => {
                context.fillText(l, x, y + i * lineHeight);
            });
            return lines.length;
        }

        function drawQuestion() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = "#34495e";
            const currentQuestion = questionsToAsk[currentQuestionIndex];
            
            const margin = 50;
            const maxWidth = canvas.width - margin * 2;
            const lineHeight = 30;
            let currentY = 0;
            let totalHeight = 0;

            ctx.font = "24px 'Roboto', sans-serif";
            const questionWords = currentQuestion.question.split(' ');
            let testLine = '';
            let questionLines = 0;
            for(let n = 0; n < questionWords.length; n++) {
                const testWidth = ctx.measureText(testLine + questionWords[n] + ' ').width;
                if (testWidth > maxWidth && n > 0) {
                    questionLines++;
                    testLine = questionWords[n] + ' ';
                } else {
                    testLine += questionWords[n] + ' ';
                }
            }
            totalHeight += (questionLines + 1) * lineHeight;

            ctx.font = "20px 'Roboto', sans-serif";
            currentQuestion.options.forEach(option => {
                const words = option.split(' ');
                let optionLines = 0;
                let testLine = '';
                for(let n = 0; n < words.length; n++) {
                    const testWidth = ctx.measureText(testLine + words[n] + ' ').width;
                    if (testWidth > maxWidth && n > 0) {
                        optionLines++;
                        testLine = words[n] + ' ';
                    } else {
                        testLine += words[n] + ' ';
                    }
                }
                totalHeight += (optionLines + 1) * lineHeight;
            });
            totalHeight += currentQuestion.options.length * 10;

            currentY = (canvas.height - totalHeight) / 2;

            ctx.font = "24px 'Roboto', sans-serif";
            ctx.textAlign = "center";
            let questionLinesDrawn = wrapText(ctx, currentQuestion.question, canvas.width / 2, currentY, maxWidth, lineHeight);
            currentY += (questionLinesDrawn + 1) * lineHeight;

            ctx.font = "20px 'Roboto', sans-serif";
            ctx.textAlign = "left";
            const optionClickableAreas = [];

            currentQuestion.options.forEach((option, index) => {
                const yPos = currentY;
                const lines = wrapText(ctx, `${index + 1}. ${option}`, margin, yPos, maxWidth, lineHeight);
                const areaHeight = (lines + 1) * lineHeight;
                optionClickableAreas.push({
                    yStart: yPos - lineHeight + 10,
                    yEnd: yPos + areaHeight
                });
                currentY += areaHeight + 10;
            });
            canvas.optionClickableAreas = optionClickableAreas;
        }

        function checkAnswer(selectedOptionIndex) {
            if (!canAnswer) return;

            clearTimeout(responseTimer);
            const currentQuestion = questionsToAsk[currentQuestionIndex];
            const selectedAnswer = currentQuestion.options[selectedOptionIndex - 1];

            userAnswers.push({
                question: currentQuestion.question,
                user_answer: selectedAnswer,
                correct_answer: currentQuestion.answer
            });

            if (selectedAnswer === currentQuestion.answer) {
                score++;
            }

            currentQuestionIndex++;
            nextQuestion();
        }

        function endQuiz() {
            const timestamp = new Date().toISOString();
            saveScore(playerName, score, userAnswers, timestamp);

            quizActive = false;
            showEndScreen();
        }

        // Funções do Modo Editor
        function showEditorScores() {
            try {
                const scores = getScores();
                const scoresList = document.getElementById('editor-scores');
                scoresList.innerHTML = '<h4>Pontuações Registradas:</h4><ul></ul>';
                const ul = scoresList.querySelector('ul');
                
                if (Object.keys(scores).length === 0) {
                    ul.innerHTML = '<li>Nenhuma pontuação registrada ainda.</li>';
                } else {
                    const sortedScores = Object.entries(scores).sort(([, a], [, b]) => b.score - a.score);

                    sortedScores.forEach(([name, data]) => {
                        const li = document.createElement('li');
                        li.dataset.name = name;
                        const participantContent = document.createElement('div');
                        participantContent.classList.add('participant-name-container');
                        const nameSpan = document.createElement('span');
                        const formattedDate = new Date(data.timestamp).toLocaleString();
                        nameSpan.innerHTML = `**${name}**: ${data.score} de ${questionsToAsk.length} pontos<br><small>${formattedDate}</small>`;
                        const deleteBtn = document.createElement('button');
                        deleteBtn.classList.add('delete-btn');
                        deleteBtn.textContent = 'Excluir';
                        deleteBtn.addEventListener('click', (event) => {
                            event.stopPropagation();
                            if (confirm(`Tem certeza que deseja excluir a pontuação de ${name}?`)) {
                                deleteParticipant(name);
                            }
                        });
                        participantContent.appendChild(nameSpan);
                        participantContent.appendChild(deleteBtn);
                        li.appendChild(participantContent);
                        const detailsContainer = document.createElement('div');
                        detailsContainer.classList.add('details-container');
                        data.answers.forEach(answer => {
                            const questionP = document.createElement('p');
                            questionP.textContent = `Pergunta: ${answer.question}`;
                            detailsContainer.appendChild(questionP);
                            const userAnswerP = document.createElement('p');
                            const isCorrect = answer.user_answer === answer.correct_answer;
                            const answerClass = isCorrect ? 'correct-answer' : 'wrong-answer';
                            userAnswerP.innerHTML = `Sua resposta: <span class="${answerClass}">${answer.user_answer}</span>`;
                            detailsContainer.appendChild(userAnswerP);
                            const correctAnswerP = document.createElement('p');
                            correctAnswerP.innerHTML = `Resposta correta: <span class="correct-answer">${answer.correct_answer}</span>`;
                            detailsContainer.appendChild(correctAnswerP);
                            detailsContainer.appendChild(document.createElement('hr'));
                        });
                        li.appendChild(detailsContainer);
                        li.addEventListener('click', () => {
                            detailsContainer.style.display = detailsContainer.style.display === 'block' ? 'none' : 'block';
                        });
                        ul.appendChild(li);
                    });
                }
                showEditorModeScreen();
                showQuestionsList();
            } catch (e) {
                console.error("Erro ao exibir pontuações:", e);
                alert("Ocorreu um erro ao exibir o modo editor. Os dados podem estar corrompidos. Tente limpar os dados e recarregar.");
                showStartScreen();
            }
        }

        // Funções de controle de tela simplificadas
        function hideAllScreens() {
            startScreen.classList.add('hidden');
            editorLoginScreen.classList.add('hidden');
            editorModeScreen.classList.add('hidden');
            canvas.classList.add('hidden');
            endScreen.classList.add('hidden');
            floatingExitButton.classList.add('hidden');
        }

        function showStartScreen() {
            hideAllScreens();
            startScreen.classList.remove('hidden');
        }

        function showEditorLoginScreen() {
            hideAllScreens();
            editorLoginScreen.classList.remove('hidden');
        }

        function showEditorModeScreen() {
            hideAllScreens();
            editorModeScreen.classList.remove('hidden');
            floatingExitButton.classList.remove('hidden');
        }

        function showQuizCanvas() {
            hideAllScreens();
            canvas.classList.remove('hidden');
        }

        function showEndScreen() {
            hideAllScreens();
            endScreen.classList.remove('hidden');
            document.getElementById('end-message').textContent = `Obrigado por participar, ${playerName}!`;
        }

        function saveAndExit() {
            saveQuestions(getQuestions());
            showStartScreen();
        }
        
        function exitWithoutSaving() {
            showStartScreen();
        }

        // Event Listeners
        startButton.addEventListener('click', startQuiz);
        editorButton.addEventListener('click', () => {
            showEditorLoginScreen();
        });
        loginButton.addEventListener('click', () => {
            if (editorPasswordInput.value.trim() === EDITOR_PASSWORD) {
                showEditorScores();
            } else {
                alert("Senha incorreta.");
            }
        });
        backToStartButton.addEventListener('click', showStartScreen);
        floatingExitButton.addEventListener('click', saveAndExit);
        simpleExitLink.addEventListener('click', exitWithoutSaving);
        restartButton.addEventListener('click', showStartScreen);
        addQuestionButton.addEventListener('click', addQuestion);
        saveQuestionsButton.addEventListener('click', () => {
            saveQuestions(getQuestions());
        });

        canvas.addEventListener('click', function(event) {
            if (!quizActive || !canAnswer) return;

            const rect = canvas.getBoundingClientRect();
            const x = event.clientX - rect.left;
            const y = event.clientY - rect.top;

            const clickableAreas = canvas.optionClickableAreas;
            for(let i = 0; i < clickableAreas.length; i++) {
                const area = clickableAreas[i];
                if (y >= area.yStart && y <= area.yEnd) {
                    checkAnswer(i + 1);
                    return;
                }
            }
        });

        questionsToAsk = getQuestions();

        showStartScreen();
    </script>
</div>

</body>
</html>
