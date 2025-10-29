<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>食物金字塔配對遊戲</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: "微軟正黑體", "Microsoft JhengHei", Arial, sans-serif;
        }
        
        body {
            background-color: #fff9e6;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
            color: #5a3921;
        }
        
        .container {
            max-width: 1000px;
            width: 100%;
            text-align: center;
        }
        
        h1 {
            color: #ff6b6b;
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 0 #ffe66d;
        }
        
        .instructions {
            background-color: #ffeaa7;
            border-radius: 20px;
            padding: 15px;
            margin-bottom: 20px;
            font-size: 1.2rem;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        
        .game-area {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 30px;
            margin-top: 20px;
        }
        
        .pyramid-container {
            width: 100%;
            display: flex;
            justify-content: center;
        }
        
        .pyramid {
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 100%;
            max-width: 600px;
        }
        
        .pyramid-level {
            display: flex;
            align-items: center;
            justify-content: center;
            border: 3px solid #fff;
            position: relative;
            background-color: rgba(255, 255, 255, 0.7);
        }
        
        .level-4 {
            width: 100%;
            height: 120px;
            background-color: #95e1d3;
            border-radius: 10px 10px 0 0;
            z-index: 1;
        }
        
        .level-3 {
            width: 75%;
            height: 100px;
            background-color: #ffe66d;
            z-index: 2;
        }
        
        .level-2 {
            width: 50%;
            height: 80px;
            background-color: #87CEEB;
            z-index: 3;
        }
        
        .level-1 {
            width: 25%;
            height: 60px;
            background-color: #ff6b6b;
            border-radius: 0 0 10px 10px;
            z-index: 4;
        }
        
        .level-title {
            font-weight: bold;
            font-size: 1.3rem;
            color: #fff;
            text-shadow: 1px 1px 0 rgba(0,0,0,0.2);
            position: absolute;
            top: 5px;
            left: 5px;
        }
        
        .drop-zone {
            width: 100%;
            height: 100%;
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            gap: 5px;
            padding: 5px;
        }
        
        .food-items {
            width: 100%;
            background-color: #ffd8a8;
            border-radius: 20px;
            padding: 20px;
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 15px;
            box-shadow: 0 6px 12px rgba(0,0,0,0.15);
        }
        
        .food-item {
            width: 100px;
            height: 100px;
            background-color: white;
            border-radius: 50%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            cursor: grab;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            transition: transform 0.2s, box-shadow 0.2s;
            font-size: 1.1rem;
            font-weight: bold;
            padding: 10px;
            text-align: center;
        }
        
        .food-item:hover {
            transform: scale(1.05);
            box-shadow: 0 6px 12px rgba(0,0,0,0.25);
        }
        
        .food-item.dragging {
            opacity: 0.7;
        }
        
        .food-icon {
            font-size: 2rem;
            margin-bottom: 5px;
        }
        
        .drop-zone.highlight {
            background-color: rgba(255,255,255,0.3);
        }
        
        .dropped-item {
            width: 50px;
            height: 50px;
            background-color: white;
            border-radius: 50%;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }
        
        .dropped-icon {
            font-size: 1.2rem;
        }
        
        .celebration {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(255,255,255,0.9);
            display: none;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 100;
        }
        
        .celebration.active {
            display: flex;
            animation: fadeIn 0.5s;
        }
        
        .celebration h2 {
            font-size: 4rem;
            color: #ff6b6b;
            margin-bottom: 20px;
            text-shadow: 3px 3px 0 #ffe66d;
        }
        
        .celebration p {
            font-size: 2rem;
            margin-bottom: 30px;
            color: #5a3921;
        }
        
        .restart-btn {
            background-color: #ff6b6b;
            color: white;
            border: none;
            border-radius: 50px;
            padding: 15px 30px;
            font-size: 1.5rem;
            cursor: pointer;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            transition: transform 0.2s;
        }
        
        .restart-btn:hover {
            transform: scale(1.05);
        }
        
        .confetti {
            position: absolute;
            width: 15px;
            height: 15px;
            background-color: #ff6b6b;
            border-radius: 50%;
            animation: fall 5s linear forwards;
        }
        
        @keyframes fall {
            0% {
                transform: translateY(-100px) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        /* 響應式設計 */
        @media (max-width: 768px) {
            h1 {
                font-size: 2rem;
            }
            
            .instructions {
                font-size: 1rem;
            }
            
            .food-item {
                width: 80px;
                height: 80px;
                font-size: 0.9rem;
            }
            
            .food-icon {
                font-size: 1.5rem;
            }
            
            .celebration h2 {
                font-size: 2.5rem;
            }
            
            .celebration p {
                font-size: 1.5rem;
            }
            
            .level-title {
                font-size: 1.1rem;
            }
        }
        
        @media (max-width: 480px) {
            .food-item {
                width: 70px;
                height: 70px;
                font-size: 0.8rem;
            }
            
            .food-icon {
                font-size: 1.2rem;
            }
            
            .level-title {
                font-size: 0.9rem;
            }
            
            .level-4 {
                height: 100px;
            }
            
            .level-3 {
                height: 80px;
            }
            
            .level-2 {
                height: 60px;
            }
            
            .level-1 {
                height: 50px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>食物金字塔配對遊戲</h1>
        
        <div class="instructions">
            <p>將食物拖放到正確的金字塔層級中！全部配對正確就贏了！</p>
        </div>
        
        <div class="game-area">
            <div class="pyramid-container">
                <div class="pyramid">
                    <div class="pyramid-level level-1">
                        <div class="level-title">吃最少</div>
                        <div class="drop-zone" data-level="1"></div>
                    </div>
                    
                    <div class="pyramid-level level-2">
                        <div class="level-title">吃適量</div>
                        <div class="drop-zone" data-level="2"></div>
                    </div>
                    
                    <div class="pyramid-level level-3">
                        <div class="level-title">吃多些</div>
                        <div class="drop-zone" data-level="3"></div>
                    </div>
                    
                    <div class="pyramid-level level-4">
                        <div class="level-title">吃最多</div>
                        <div class="drop-zone" data-level="4"></div>
                    </div>
                </div>
            </div>
            
            <div class="food-items">
                <!-- 食物項目將由JavaScript生成 -->
            </div>
        </div>
    </div>
    
    <div class="celebration">
        <h2>恭喜！</h2>
        <p>你成功配對了所有食物！</p>
        <button class="restart-btn">再玩一次</button>
    </div>

    <script>
        // 食物數據（已用義大利麵替代玉米）
        const foodItems = [
            { id: 1, name: "糖果", level: 1, emoji: "🍬" },
            { id: 2, name: "薯片", level: 1, emoji: "🍟" },
            { id: 3, name: "蛋糕", level: 1, emoji: "🍰" },
            { id: 4, name: "汽水", level: 1, emoji: "🥤" },
            { id: 5, name: "雞肉", level: 2, emoji: "🍗" },
            { id: 6, name: "魚", level: 2, emoji: "🐟" },
            { id: 7, name: "牛奶", level: 2, emoji: "🥛" },
            { id: 8, name: "雞蛋", level: 2, emoji: "🥚" },
            { id: 9, name: "蘋果", level: 3, emoji: "🍎" },
            { id: 10, name: "香蕉", level: 3, emoji: "🍌" },
            { id: 11, name: "胡蘿蔔", level: 3, emoji: "🥕" },
            { id: 12, name: "花椰菜", level: 3, emoji: "🥦" },
            { id: 13, name: "麵包", level: 4, emoji: "🍞" },
            { id: 14, name: "米飯", level: 4, emoji: "🍚" },
            { id: 15, name: "麵條", level: 4, emoji: "🍜" },
            { id: 16, name: "義大利麵", level: 4, emoji: "🍝" }  // 用義大利麵替代玉米
        ];

        // 初始化遊戲
        function initGame() {
            const foodItemsContainer = document.querySelector('.food-items');
            foodItemsContainer.innerHTML = '';
            
            // 隨機排序食物
            const shuffledFoods = [...foodItems].sort(() => Math.random() - 0.5);
            
            // 生成食物項目
            shuffledFoods.forEach(food => {
                const foodElement = document.createElement('div');
                foodElement.className = 'food-item';
                foodElement.draggable = true;
                foodElement.dataset.id = food.id;
                foodElement.dataset.level = food.level;
                
                foodElement.innerHTML = `
                    <div class="food-icon">${food.emoji}</div>
                    <div>${food.name}</div>
                `;
                
                foodItemsContainer.appendChild(foodElement);
            });
            
            // 清空所有放置區域
            document.querySelectorAll('.drop-zone').forEach(zone => {
                zone.innerHTML = '';
                zone.classList.remove('highlight');
            });
            
            // 隱藏慶祝畫面
            document.querySelector('.celebration').classList.remove('active');
            
            // 添加拖放事件監聽器
            setupDragAndDrop();
        }
        
        // 設置拖放功能
        function setupDragAndDrop() {
            const foodItems = document.querySelectorAll('.food-item');
            const dropZones = document.querySelectorAll('.drop-zone');
            
            // 拖動開始
            foodItems.forEach(item => {
                item.addEventListener('dragstart', function(e) {
                    e.dataTransfer.setData('text/plain', this.dataset.id);
                    this.classList.add('dragging');
                });
                
                item.addEventListener('dragend', function() {
                    this.classList.remove('dragging');
                });
            });
            
            // 拖動經過放置區域
            dropZones.forEach(zone => {
                zone.addEventListener('dragover', function(e) {
                    e.preventDefault();
                    this.classList.add('highlight');
                });
                
                zone.addEventListener('dragleave', function() {
                    this.classList.remove('highlight');
                });
                
                // 放置
                zone.addEventListener('drop', function(e) {
                    e.preventDefault();
                    this.classList.remove('highlight');
                    
                    const foodId = e.dataTransfer.getData('text/plain');
                    const foodItem = document.querySelector(`.food-item[data-id="${foodId}"]`);
                    const correctLevel = foodItem.dataset.level;
                    const dropZoneLevel = this.dataset.level;
                    
                    // 檢查是否正確放置
                    if (correctLevel === dropZoneLevel) {
                        // 創建放置的食物項目
                        const droppedItem = document.createElement('div');
                        droppedItem.className = 'dropped-item';
                        droppedItem.innerHTML = `
                            <div class="dropped-icon">${foodItem.querySelector('.food-icon').textContent}</div>
                            <div>${foodItem.querySelector('div:last-child').textContent}</div>
                        `;
                        
                        this.appendChild(droppedItem);
                        foodItem.style.visibility = 'hidden';
                        
                        // 檢查遊戲是否完成
                        checkGameCompletion();
                    } else {
                        // 錯誤放置的視覺反饋
                        this.style.backgroundColor = 'rgba(255,0,0,0.3)';
                        setTimeout(() => {
                            this.style.backgroundColor = '';
                        }, 500);
                    }
                });
            });
        }
        
        // 檢查遊戲是否完成
        function checkGameCompletion() {
            const allFoods = document.querySelectorAll('.food-item');
            const hiddenFoods = document.querySelectorAll('.food-item[style*="visibility: hidden"]');
            
            if (allFoods.length === hiddenFoods.length) {
                // 遊戲完成，顯示慶祝畫面
                showCelebration();
            }
        }
        
        // 顯示慶祝畫面
        function showCelebration() {
            const celebration = document.querySelector('.celebration');
            celebration.classList.add('active');
            
            // 添加彩色紙屑效果
            createConfetti();
        }
        
        // 創建彩色紙屑效果
        function createConfetti() {
            const colors = ['#ff6b6b', '#4ecdc4', '#ffe66d', '#95e1d3', '#a5d8ff', '#ffd8a8'];
            const celebration = document.querySelector('.celebration');
            
            for (let i = 0; i < 100; i++) {
                const confetti = document.createElement('div');
                confetti.className = 'confetti';
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.animationDuration = (Math.random() * 3 + 2) + 's';
                confetti.style.animationDelay = Math.random() * 2 + 's';
                
                celebration.appendChild(confetti);
                
                // 移除紙屑元素
                setTimeout(() => {
                    confetti.remove();
                }, 7000);
            }
        }
        
        // 重新開始遊戲
        document.querySelector('.restart-btn').addEventListener('click', initGame);
        
        // 初始化遊戲
        window.addEventListener('load', initGame);
    </script>
</body>
</html>
