const boardEl = document.getElementById('board');
const statusEl = document.getElementById('status');
const game = new Chess();

let selectedSquare = null;
let possibleMoves = [];
let mode = 'ai';
let playerColor = 'w';

let peer = null;
let conn = null;

const pieceSymbols = {
    'p': '♟', 'r': '♜', 'n': '♞', 'b': '♝', 'q': '♛', 'k': '♚',
    'P': '♙', 'R': '♖', 'N': '♘', 'B': '♗', 'Q': '♕', 'K': '♔'
};

function renderBoard() {
    boardEl.innerHTML = '';
    const board = game.board();
    const isFlipped = (mode === 'online' && playerColor === 'b');

    for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
            const row = isFlipped ? 7 - r : r;
            const col = isFlipped ? 7 - c : c;

            const squareName = String.fromCharCode(97 + col) + (8 - row);
            const piece = board[row][col];

            const sqEl = document.createElement('div');
            sqEl.className = 'square ' + ((row + col) % 2 === 0 ? 'light' : 'dark');
            sqEl.dataset.square = squareName;

            if (selectedSquare === squareName) sqEl.classList.add('selected');
            if (possibleMoves.includes(squareName)) sqEl.classList.add('possible');

            if (piece) {
                const symbolKey = piece.color === 'w' ? piece.type.toUpperCase() : piece.type.toLowerCase();
                sqEl.textContent = pieceSymbols[symbolKey];
            }

            sqEl.onclick = () => onSquareClick(squareName);
            boardEl.appendChild(sqEl);
        }
    }
    updateStatus();
}

function onSquareClick(square) {
    if (game.game_over()) return;
    if (mode === 'ai' && game.turn() !== 'w') return;
    if (mode === 'online' && game.turn() !== playerColor) return;
    if (mode === 'online' && !conn) {
        alert('Сначала подключитесь к другу!');
        return;
    }

    if (possibleMoves.includes(square)) {
        const moveObj = { from: selectedSquare, to: square, promotion: 'q' };
        const move = game.move(moveObj);
        
        if (move) {
            selectedSquare = null;
            possibleMoves = [];
            renderBoard();

            if (mode === 'ai') {
                setTimeout(makeAIMove, 250);
            } else if (mode === 'online' && conn) {
                conn.send({ type: 'move', move: moveObj });
            }
            return;
        }
    }

    const piece = game.get(square);
    if (piece && piece.color === game.turn()) {
        selectedSquare = square;
        const moves = game.moves({ square: square, verbose: true });
        possibleMoves = moves.map(m => m.to);
    } else {
        selectedSquare = null;
        possibleMoves = [];
    }
    renderBoard();
}

function updateStatus() {
    let status = '';
    const turn = game.turn() === 'w' ? 'Белых' : 'Черных';

    if (game.in_checkmate()) {
        status = `Мат! Победили ${game.turn() === 'w' ? 'Черные' : 'Белые'}`;
    } else if (game.in_draw()) {
        status = 'Ничья!';
    } else {
        status = `Ход: ${turn}`;
        if (game.in_check()) status += ' (ШАХ!)';
    }
    statusEl.textContent = status;
}

function startNewGame() {
    game.reset();
    selectedSquare = null;
    possibleMoves = [];
    playerColor = 'w';
    renderBoard();
}

const pieceValues = { 'p': 10, 'n': 30, 'b': 30, 'r': 50, 'q': 90, 'k': 900 };

function evaluateBoard(board) {
    let total = 0;
    for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
            const p = board[r][c];
            if (p) {
                const val = pieceValues[p.type];
                total += (p.color === 'b' ? val : -val);
            }
        }
    }
    return total;
}

function minimax(depth, isMaximizing, alpha, beta) {
    if (depth === 0 || game.game_over()) {
        return evaluateBoard(game.board());
    }

    const moves = game.moves();
    if (isMaximizing) {
        let maxEval = -Infinity;
        for (let move of moves) {
            game.move(move);
            const ev = minimax(depth - 1, false, alpha, beta);
            game.undo();
            maxEval = Math.max(maxEval, ev);
            alpha = Math.max(alpha, ev);
            if (beta <= alpha) break;
        }
        return maxEval;
    } else {
        let minEval = Infinity;
        for (let move of moves) {
            game.move(move);
            const ev = minimax(depth - 1, true, alpha, beta);
            game.undo();
            minEval = Math.min(minEval, ev);
            beta = Math.min(beta, ev);
            if (beta <= alpha) break;
        }
        return minEval;
    }
}

function makeAIMove() {
    if (game.game_over()) return;
    const level = document.getElementById('ai-level').value;
    const moves = game.moves();
    let chosenMove = null;

    if (level === '1') {
        chosenMove = moves[Math.floor(Math.random() * moves.length)];
    } else if (level === '2') {
        let bestVal = -Infinity;
        moves.sort(() => Math.random() - 0.5);
        for (let move of moves) {
            game.move(move);
            const val = evaluateBoard(game.board());
            game.undo();
            if (val > bestVal) {
                bestVal = val;
                chosenMove = move;
            }
        }
    } else {
        let bestVal = -Infinity;
        moves.sort(() => Math.random() - 0.5);
        for (let move of moves) {
            game.move(move);
            const val = minimax(2, false, -Infinity, Infinity);
            game.undo();
            if (val > bestVal) {
                bestVal = val;
                chosenMove = move;
            }
        }
    }

    game.move(chosenMove);
    renderBoard();
}

function toggleMode() {
    mode = document.getElementById('game-mode').value;
    const aiBox = document.getElementById('ai-settings');
    const onlineBox = document.getElementById('online-settings');

    if (mode === 'ai') {
        aiBox.style.display = 'flex';
        onlineBox.style.display = 'none';
        startNewGame();
    } else {
        aiBox.style.display = 'none';
        onlineBox.style.display = 'flex';
        initPeer();
    }
}

function initPeer() {
    if (peer) return;
    peer = new Peer();

    peer.on('open', (id) => {
        document.getElementById('my-id').textContent = id;
    });

    peer.on('connection', (connection) => {
        conn = connection;
        playerColor = 'w';
        game.reset();
        setupConnectionHandlers();
        alert('Друг подключился! Вы играете Белыми.');
        renderBoard();
    });
}

function connectToFriend() {
    const friendId = document.getElementById('friend-id').value.trim();
    if (!friendId) return alert('Введите ID друга');

    conn = peer.connect(friendId);
    playerColor = 'b';
    game.reset();

    conn.on('open', () => {
        setupConnectionHandlers();
        alert('Подключено! Вы играете Черными.');
        renderBoard();
    });
}

function setupConnectionHandlers() {
    conn.on('data', (data) => {
        if (data.type === 'move') {
            game.move(data.move);
            renderBoard();
        }
    });
    conn.on('close', () => {
        alert('Соперник отключился');
        conn = null;
    });
}

function copyId() {
    const idText = document.getElementById('my-id').textContent;
    navigator.clipboard.writeText(idText);
    alert('ID скопирован! Отправьте его другу.');
}

renderBoard();
