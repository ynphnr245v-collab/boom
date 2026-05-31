<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <title>流暢切換節拍器</title>
    <style>
        body { font-family: sans-serif; display: flex; flex-direction: column; align-items: center; padding: 20px; }
        .controls { margin: 20px; padding: 20px; border: 1px solid #ccc; border-radius: 8px; }
        #display { display: flex; gap: 20px; margin: 30px; }
        .num { font-size: 60px; font-weight: bold; color: #ccc; transition: color 0.05s; }
        .num.active { color: #ff4757; text-shadow: 0 0 20px #ff4757; }
        #info { font-size: 20px; margin-top: 10px; }
    </style>
</head>
<body>

    <h1>節拍器 (調整速度不中斷)</h1>
    <div class="controls">
        <label>BPM: <input type="number" id="bpm" value="120" min="40" max="240"></label>
        <button id="startBtn">開始播放</button>
    </div>

    <div id="display">
        <div class="num" id="n0">1</div>
        <div class="num" id="n1">2</div>
        <div class="num" id="n2">3</div>
        <div class="num" id="n3">4</div>
    </div>
    <div id="info">準備就緒</div>

    <script>
        const bpmInput = document.getElementById('bpm');
        const startBtn = document.getElementById('startBtn');
        const info = document.getElementById('info');
        const numElements = [document.getElementById('n0'), document.getElementById('n1'), document.getElementById('n2'), document.getElementById('n3')];
        
        let audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        let isPlaying = false;
        
        // 狀態變數：放在外面，讓它們在調整速度時能被保留
        let combIdx = 0;
        let noteIdx = 0;
        let cycleCount = 0;

        function getPermutations(arr) {
            let results = [];
            const permute = (m, memo = []) => {
                if (m.length === 0) results.push(memo);
                else {
                    for (let i = 0; i < m.length; i++) {
                        let curr = m.slice();
                        let next = curr.splice(i, 1);
                        permute(curr.slice(), memo.concat(next));
                    }
                }
            };
            permute(arr);
            return results;
        }

        const combinations = getPermutations([1, 2, 3, 4]);
        let nextNoteTime = 0;

        function playTone(freq, time) {
            let osc = audioCtx.createOscillator();
            let env = audioCtx.createGain();
            osc.frequency.value = freq;
            osc.type = 'square';
            env.gain.value = 0.1;
            osc.connect(env);
            env.connect(audioCtx.destination);
            osc.start(time);
            env.gain.exponentialRampToValueAtTime(0.001, time + 0.05);
            osc.stop(time + 0.05);
        }

        function scheduler() {
            if (!isPlaying) return;
            
            // 只要時間到了就排程下一拍
            while (nextNoteTime < audioCtx.currentTime + 0.1) {
                let currentComb = combinations[combIdx];
                
                // 更新介面
                numElements.forEach((el, i) => {
                    el.innerText = currentComb[i];
                    el.className = (i === noteIdx) ? 'num active' : 'num';
                });
                info.innerText = `目前組合: ${currentComb.join('')} | 循環: ${cycleCount + 1}/8`;

                // 播放聲音
                playTone(noteIdx === 0 ? 880 : 440, nextNoteTime);

                // 更新狀態
                noteIdx++;
                if (noteIdx >= 4) {
                    noteIdx = 0;
                    cycleCount++;
                    if (cycleCount >= 8) {
                        cycleCount = 0;
                        combIdx = (combIdx + 1) % combinations.length;
                    }
                }
                
                // 這裡動態讀取最新的 BPM 值
                let secondsPerBeat = 60.0 / parseFloat(bpmInput.value);
                nextNoteTime += secondsPerBeat;
            }
            requestAnimationFrame(scheduler);
        }

        startBtn.onclick = () => {
            if (isPlaying) {
                isPlaying = false;
                startBtn.innerText = "開始播放";
            } else {
                isPlaying = true;
                startBtn.innerText = "停止";
                // 確保從當前時間開始排程
                nextNoteTime = audioCtx.currentTime;
                scheduler();
            }
        };
    </script>
</body>
</html>
