<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ejercicio de Verdadero o Falso - Conceptos TIC</title>
    <!-- Tailwind CSS para diseño rápido y bonito -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Estilos personalizados para animaciones */
        .fade-in {
            animation: fadeIn 0.5s ease-in-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .correct-anim {
            background-color: #d1fae5; /* green-100 */
            border-color: #10b981; /* green-500 */
        }
        .incorrect-anim {
            background-color: #fee2e2; /* red-100 */
            border-color: #ef4444; /* red-500 */
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800 font-sans min-h-screen flex flex-col">

    <!-- Encabezado -->
    <header class="bg-blue-600 text-white p-6 shadow-md">
        <div class="max-w-4xl mx-auto">
            <h1 class="text-3xl font-bold text-center">Test de Conceptos TIC</h1>
            <p class="text-center mt-2 text-blue-100">Responde Verdadero o Falso según las definiciones del glosario.</p>
        </div>
    </header>

    <!-- Contenedor Principal -->
    <main class="flex-grow p-4">
        <div class="max-w-3xl mx-auto bg-white rounded-xl shadow-lg overflow-hidden relative min-h-[400px]">
            
            <!-- Barra de progreso -->
            <div class="w-full bg-gray-200 h-2">
                <div id="progress-bar" class="bg-blue-500 h-2 transition-all duration-300" style="width: 0%"></div>
            </div>

            <div class="p-6 md:p-8">
                
                <!-- Sección de Juego -->
                <div id="quiz-container">
                    <div class="flex justify-between items-center mb-6 text-sm text-gray-500 font-semibold">
                        <span id="question-counter">Pregunta 1 de 20</span>
                        <span id="score-display" class="text-blue-600">Aciertos: 0</span>
                    </div>

                    <div id="question-area" class="fade-in">
                        <h2 id="question-text" class="text-xl md:text-2xl font-bold mb-8 text-gray-800 leading-relaxed">
                            <!-- La pregunta se insertará aquí -->
                        </h2>

                        <!-- Botón de Pista -->
                        <div class="mb-6">
                            <button onclick="toggleHint()" class="text-sm text-amber-600 hover:text-amber-700 font-medium flex items-center gap-2 focus:outline-none">
                                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z" />
                                </svg>
                                <span id="hint-label">Ver Pista</span>
                            </button>
                            <div id="hint-text" class="hidden mt-2 p-3 bg-amber-50 text-amber-800 text-sm rounded border border-amber-200 italic">
                                <!-- La pista se insertará aquí -->
                            </div>
                        </div>

                        <!-- Botones de Respuesta -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4" id="options-container">
                            <button onclick="checkAnswer(true)" class="py-4 px-6 rounded-lg border-2 border-gray-200 hover:border-blue-500 hover:bg-blue-50 transition-all font-semibold text-lg text-left group">
                                <span class="inline-block w-6 h-6 bg-gray-200 rounded-full mr-3 group-hover:bg-blue-500 text-white text-center text-sm leading-6 transition-colors">V</span>
                                Verdadero
                            </button>
                            <button onclick="checkAnswer(false)" class="py-4 px-6 rounded-lg border-2 border-gray-200 hover:border-red-500 hover:bg-red-50 transition-all font-semibold text-lg text-left group">
                                <span class="inline-block w-6 h-6 bg-gray-200 rounded-full mr-3 group-hover:bg-red-500 text-white text-center text-sm leading-6 transition-colors">F</span>
                                Falso
                            </button>
                        </div>
                    </div>

                    <!-- Retroalimentación (Oculta al inicio) -->
                    <div id="feedback-area" class="hidden mt-6 p-4 rounded-lg border-l-4 fade-in">
                        <h3 id="feedback-title" class="font-bold text-lg mb-1"></h3>
                        <p id="feedback-rationale" class="text-gray-700"></p>
                        <button onclick="nextQuestion()" class="mt-4 bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 px-6 rounded shadow transition-colors">
                            Siguiente Pregunta
                        </button>
                    </div>
                </div>

                <!-- Pantalla Final (Oculta al inicio) -->
                <div id="result-screen" class="hidden text-center py-10 fade-in">
                    <div class="mb-6 inline-flex p-4 rounded-full bg-blue-100 text-blue-600">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                        </svg>
                    </div>
                    <h2 class="text-3xl font-bold text-gray-800 mb-2">¡Completado!</h2>
                    <p class="text-gray-600 text-lg mb-6">Has respondido todas las preguntas.</p>
                    
                    <div class="text-5xl font-bold text-blue-600 mb-2" id="final-score">0/20</div>
                    <p class="text-gray-500 mb-8">Puntuación Final</p>

                    <button onclick="restartQuiz()" class="bg-gray-800 hover:bg-gray-900 text-white font-bold py-3 px-8 rounded-lg shadow-lg transition-transform transform hover:-translate-y-1">
                        Intentar de nuevo
                    </button>
                </div>

            </div>
        </div>
        
        <div class="text-center mt-6 text-gray-400 text-sm">
            <p>Basado en el documento "GLOSARIO"</p>
        </div>
    </main>

    <script>
        // --- BASE DE DATOS DE PREGUNTAS ---
        const questionsDB = [
            {
                text: "El hardware se refiere al conjunto de programas o aplicaciones que dan instrucciones al ordenador.",
                isTrue: false,
                rationale: "El hardware son las partes físicas y tangibles (cables, chips, pantalla). Los programas son el software.",
                hint: "Piensa si puedes tocar físicamente un programa de ordenador o si es algo lógico."
            },
            {
                text: "El software libre de código abierto permite el acceso a su código fuente para estudiarlo o modificarlo.",
                isTrue: true,
                rationale: "Correcto. A diferencia del software privativo, su licencia permite acceder al 'plano de construcción' del programa.",
                hint: "El término 'abierto' sugiere que no hay secretos en cómo está construido."
            },
            {
                text: "El Bluetooth utiliza cables de fibra óptica para transmitir datos entre dispositivos.",
                isTrue: false,
                rationale: "Falso. El Bluetooth es una tecnología inalámbrica que funciona por radiofrecuencia.",
                hint: "¿Necesitas enchufar un cable para conectar tus auriculares inalámbricos al móvil?"
            },
            {
                text: "Un buscador (como Google) es un programa que escanea internet continuamente para ofrecer resultados.",
                isTrue: true,
                rationale: "Correcto. Rastrean la red para indexar información y mostrártela cuando buscas palabras clave.",
                hint: "Es la herramienta que usas cuando tienes una duda y quieres respuestas de diferentes webs."
            },
            {
                text: "Una 'Cookie' es un pequeño chip físico que se instala dentro de tu ordenador para espiarte.",
                isTrue: false,
                rationale: "Falso. Una cookie es un pequeño archivo de datos (software) que el navegador guarda, no un componente físico.",
                hint: "Aunque se llame galleta, no es un objeto, es información digital sobre tu visita a una web."
            },
            {
                text: "La digitalización consiste en transformar actividades presenciales en digitales para obtener el mismo resultado.",
                isTrue: true,
                rationale: "Correcto. Ejemplo: hacer una transferencia bancaria desde la app móvil en lugar de ir a la oficina.",
                hint: "Es lo que ocurre cuando dejas de usar papel y empiezas a usar pantallas para un trámite."
            },
            {
                text: "Los dispositivos vestibles (wearables) son ordenadores de escritorio diseñados para oficinas.",
                isTrue: false,
                rationale: "Falso. Los wearables se llevan puestos en el cuerpo, como relojes inteligentes o pulseras de actividad.",
                hint: "La palabra inglesa 'wear' significa vestir o llevar puesto."
            },
            {
                text: "Las 'Fake news' tienen como objetivo principal informar con veracidad y objetividad.",
                isTrue: false,
                rationale: "Falso. Su objetivo es manipular la opinión pública presentando mentiras como verdades.",
                hint: "La traducción literal es 'noticias falsas'."
            },
            {
                text: "La identidad digital está formada por los datos que dejamos en internet (fotos, comentarios, ubicación).",
                isTrue: true,
                rationale: "Correcto. Es nuestra imagen y rastro en el mundo online.",
                hint: "Piensa en todo lo que un desconocido podría saber de ti solo mirando tus redes sociales."
            },
            {
                text: "La Inteligencia Artificial (IA) es la simulación de la inteligencia humana en una máquina.",
                isTrue: true,
                rationale: "Correcto. Busca que las máquinas realicen tareas que normalmente requieren razonamiento humano.",
                hint: "Son máquinas intentando 'pensar' o aprender como nosotros."
            },
            {
                text: "El Malware es un tipo de software diseñado para proteger tu ordenador de virus.",
                isTrue: false,
                rationale: "Falso. Malware significa 'software malicioso' y su fin es dañar o infiltrarse en el sistema.",
                hint: "El prefijo 'mal' indica malas intenciones, no protección."
            },
            {
                text: "Un navegador web interpreta el código de las páginas para que puedas verlas gráficamente.",
                isTrue: true,
                rationale: "Correcto. Sin el navegador, solo veríamos líneas de código incomprensibles.",
                hint: "Es el programa (como Chrome o Edge) que abres para entrar a internet."
            },
            {
                text: "Almacenar en la 'Nube' significa guardar tus datos en un pendrive que llevas contigo.",
                isTrue: false,
                rationale: "Falso. La nube almacena datos en servidores remotos a través de internet, sin dispositivos físicos locales.",
                hint: "Si está en la nube, está 'en el aire' (internet), no en tu bolsillo."
            },
            {
                text: "La obsolescencia programada es cuando un producto se diseña para dejar de funcionar tras un tiempo calculado.",
                isTrue: true,
                rationale: "Correcto. El fabricante limita la vida útil para incentivar que compres un modelo nuevo.",
                hint: "¿Alguna vez has sentido que un aparato se rompe justo cuando acaba la garantía?"
            },
            {
                text: "La Realidad Virtual crea en el usuario la sensación de estar inmerso en un entorno simulado.",
                isTrue: true,
                rationale: "Correcto. Utiliza tecnología para generar un mundo artificial que parece real.",
                hint: "Normalmente usas unas gafas especiales para 'entrar' en este mundo digital."
            },
            {
                text: "Un Sistema Operativo es un programa simple que solo sirve para escribir textos.",
                isTrue: false,
                rationale: "Falso. Es el software principal que gestiona todo el hardware y permite ejecutar otros programas.",
                hint: "Sin él (como Windows o Android), tu dispositivo no encendería correctamente."
            },
            {
                text: "El 'Smishing' es una estafa realizada a través de mensajes de texto (SMS).",
                isTrue: true,
                rationale: "Correcto. Los delincuentes se hacen pasar por entidades legítimas vía SMS.",
                hint: "El nombre es una mezcla de 'SMS' y 'Phishing' (pesca de datos)."
            },
            {
                text: "El Spam es el correo electrónico que has solicitado y deseas recibir.",
                isTrue: false,
                rationale: "Falso. El Spam es correo basura, masivo y no deseado.",
                hint: "Suele ir directo a una carpeta donde se guardan los correos molestos o publicidad."
            },
            {
                text: "El Spyware es un programa espía que recopila información sobre ti sin que lo sepas.",
                isTrue: true,
                rationale: "Correcto. Su objetivo esencial es el espionaje de datos personales.",
                hint: "Viene de la palabra 'spy' (espía)."
            },
            {
                text: "Una Red Social es una plataforma donde los usuarios intercambian contenidos con su comunidad.",
                isTrue: true,
                rationale: "Correcto. Permite compartir vídeos, fotos y textos con amigos o seguidores.",
                hint: "Instagram, TikTok o Facebook son ejemplos perfectos de esto."
            }
        ];

        // --- LÓGICA DEL JUEGO ---
        let currentQuestionIndex = 0;
        let score = 0;
        let quizEnded = false;

        // Referencias al DOM
        const questionTextEl = document.getElementById('question-text');
        const questionCounterEl = document.getElementById('question-counter');
        const scoreDisplayEl = document.getElementById('score-display');
        const progressBarEl = document.getElementById('progress-bar');
        
        const hintTextEl = document.getElementById('hint-text');
        const hintLabelEl = document.getElementById('hint-label');
        
        const feedbackAreaEl = document.getElementById('feedback-area');
        const feedbackTitleEl = document.getElementById('feedback-title');
        const feedbackRationaleEl = document.getElementById('feedback-rationale');
        
        const quizContainerEl = document.getElementById('quiz-container');
        const resultScreenEl = document.getElementById('result-screen');
        const finalScoreEl = document.getElementById('final-score');
        const optionsContainer = document.getElementById('options-container');

        // Inicializar
        function initQuiz() {
            currentQuestionIndex = 0;
            score = 0;
            quizEnded = false;
            
            quizContainerEl.classList.remove('hidden');
            resultScreenEl.classList.add('hidden');
            updateScoreDisplay();
            loadQuestion();
        }

        function loadQuestion() {
            const currentQ = questionsDB[currentQuestionIndex];
            
            // Resetear UI
            questionTextEl.textContent = currentQ.text;
            questionCounterEl.textContent = `Pregunta ${currentQuestionIndex + 1} de ${questionsDB.length}`;
            
            // Ocultar feedback y pistas previas
            feedbackAreaEl.classList.add('hidden');
            feedbackAreaEl.className = "hidden mt-6 p-4 rounded-lg border-l-4 fade-in"; // Reset clases
            hintTextEl.classList.add('hidden');
            hintLabelEl.textContent = "Ver Pista";
            hintTextEl.textContent = currentQ.hint;

            // Habilitar botones
            const buttons = optionsContainer.getElementsByTagName('button');
            for(let btn of buttons) {
                btn.disabled = false;
                btn.classList.remove('opacity-50', 'cursor-not-allowed');
            }

            // Actualizar barra de progreso
            const progress = ((currentQuestionIndex) / questionsDB.length) * 100;
            progressBarEl.style.width = `${progress}%`;
        }

        function toggleHint() {
            if (hintTextEl.classList.contains('hidden')) {
                hintTextEl.classList.remove('hidden');
                hintLabelEl.textContent = "Ocultar Pista";
            } else {
                hintTextEl.classList.add('hidden');
                hintLabelEl.textContent = "Ver Pista";
            }
        }

        function checkAnswer(userAnswer) {
            if (quizEnded) return;

            const currentQ = questionsDB[currentQuestionIndex];
            const isCorrect = (userAnswer === currentQ.isTrue);

            // Deshabilitar botones para evitar doble clic
            const buttons = optionsContainer.getElementsByTagName('button');
            for(let btn of buttons) {
                btn.disabled = true;
                btn.classList.add('opacity-50', 'cursor-not-allowed');
            }

            // Mostrar feedback
            feedbackAreaEl.classList.remove('hidden');
            
            if (isCorrect) {
                score++;
                feedbackAreaEl.classList.add('bg-green-50', 'border-green-500', 'text-green-800');
                feedbackTitleEl.textContent = "¡Correcto!";
                feedbackTitleEl.className = "font-bold text-lg mb-1 text-green-700";
            } else {
                feedbackAreaEl.classList.add('bg-red-50', 'border-red-500', 'text-red-800');
                feedbackTitleEl.textContent = "Incorrecto";
                feedbackTitleEl.className = "font-bold text-lg mb-1 text-red-700";
            }

            feedbackRationaleEl.textContent = currentQ.rationale;
            updateScoreDisplay();
        }

        function nextQuestion() {
            currentQuestionIndex++;
            
            if (currentQuestionIndex < questionsDB.length) {
                loadQuestion();
            } else {
                showResults();
            }
        }

        function showResults() {
            quizEnded = true;
            quizContainerEl.classList.add('hidden');
            resultScreenEl.classList.remove('hidden');
            finalScoreEl.textContent = `${score}/${questionsDB.length}`;
            progressBarEl.style.width = '100%';
        }

        function updateScoreDisplay() {
            scoreDisplayEl.textContent = `Aciertos: ${score}`;
        }

        function restartQuiz() {
            initQuiz();
        }

        // Arrancar el juego al cargar
        initQuiz();

    </script>
</body>
</html># verdadero-o-falso
