<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bầu Trời Kỷ Niệm Lớp Mình</title>
    <style>
        body { margin: 0; overflow: hidden; background: #00050a; font-family: 'Segoe UI', sans-serif; }
        canvas { display: block; }

        /* Giao diện nhập liệu */
        #ui-layer {
            position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
            background: rgba(10, 15, 30, 0.9); padding: 30px; border-radius: 20px;
            color: white; text-align: center; z-index: 100; width: 320px;
            border: 1px solid rgba(255, 255, 255, 0.1); box-shadow: 0 0 40px rgba(0,0,0,0.8);
        }
        h2 { margin-top: 0; color: #00d2ff; font-size: 22px; text-transform: uppercase; }
        input, select, textarea {
            width: 100%; margin: 10px 0; padding: 12px; border-radius: 8px; 
            border: 1px solid #333; background: #0a0a1a; color: white; box-sizing: border-box;
            outline: none;
        }
        button {
            background: linear-gradient(45deg, #00d2ff, #3a7bd5); color: white;
            border: none; padding: 12px; border-radius: 25px; cursor: pointer; 
            font-weight: bold; width: 100%; margin-top: 10px; transition: 0.3s;
        }
        button:hover { transform: scale(1.05); box-shadow: 0 0 20px rgba(0, 210, 255, 0.5); }

        /* Bảng thông tin pháo hoa */
        #info-card {
            position: absolute; background: rgba(0, 0, 0, 0.9); color: white;
            padding: 15px; border-radius: 12px; display: none; 
            border: 2px solid; pointer-events: none; z-index: 200;
            width: 220px; box-shadow: 0 0 20px rgba(255,255,255,0.2);
        }
    </style>
</head>
<body>

    <div id="ui-layer">
        <h2>✨ KHÔNG GIAN LỚP</h2>
        <input type="text" id="name" placeholder="Tên của bạn...">
        <input type="text" id="sbd" placeholder="Số báo danh (1-41)...">
        <select id="role">
            <option value="Học sinh">Học sinh</option>
            <option value="Giáo viên">Giáo viên</option>
        </select>
        <textarea id="wish" rows="3" placeholder="Lời chúc ý nghĩa..."></textarea>
        <button id="btn-start">BẮN PHÁO HOA</button>
    </div>

    <div id="info-card"></div>
    <canvas id="canvas"></canvas>

<script type="module">
    // --- KẾT NỐI FIREBASE (ĐỒNG BỘ MỌI NGƯỜI) ---
    import { initializeApp } from "https://www.gstatic.com/firebasejs/9.17.1/firebase-app.js";
    import { getDatabase, ref, push, onChildAdded } from "https://www.gstatic.com/firebasejs/9.17.1/firebase-database.js";

    // THAY THẾ CẤU HÌNH FIREBASE CỦA BẠN VÀO ĐÂY
    const firebaseConfig = {
        apiKey: "YOUR_API_KEY",
        authDomain: "YOUR_PROJECT.firebaseapp.com",
        databaseURL: "https://YOUR_PROJECT.firebaseio.com",
        projectId: "YOUR_PROJECT",
        storageBucket: "YOUR_PROJECT.appspot.com",
        messagingSenderId: "YOUR_ID",
        appId: "YOUR_APP_ID"
    };

    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);
    const fwRef = ref(db, 'fireworks');

    // --- LOGIC ĐỒ HỌA PHÁO HOA ---
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');
    const infoCard = document.getElementById('info-card');

    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    let fireworks = [];
    let stars = [];
    let camera = { x: 0, y: 0, zoom: 1, targetZoom: 1, targetX: 0, targetY: 0 };
    let selectedF = null;
    let usedPositions = new Set();

    // Khởi tạo sao nền trôi
    for(let i=0; i<250; i++) {
        stars.push({
            x: Math.random() * canvas.width,
            y: Math.random() * canvas.height,
            size: Math.random() * 1.5,
            vx: (Math.random() - 0.5) * 0.1,
            vy: (Math.random() - 0.5) * 0.1
        });
    }

    class Trail {
        constructor(angle, hue) {
            this.angle = angle;
            this.hue = hue;
            this.length = 0;
            this.maxLength = Math.random() * 70 + 50;
            this.opacity = 1;
            this.isFading = false;
            this.speed = Math.random() * 1.2 + 1;
            this.curve = (Math.random() - 0.5) * 0.12;
        }
        update() {
            if (!this.isFading) {
                this.length += this.speed;
                if (this.length >= this.maxLength) this.isFading = true;
            } else {
                this.opacity -= 0.012;
            }
            return this.opacity > 0;
        }
    }

    class Firework {
        constructor(data) {
            this.data = data;
            this.status = 'flying';
            this.speed = 6;
            this.hue = Math.random() * 360;
            this.trails = [];
            this.numTia = 80;

            // Tính toán vị trí nổ cao và đồng đều
            const cols = 7, rows = 6;
            const minY = canvas.height * 0.12, maxY = canvas.height * 0.58;
            const minX = canvas.width * 0.15, maxX = canvas.width * 0.85;

            let sbdNum = parseInt(data.sbd) || 0;
            let gridIdx = sbdNum % (cols * rows);
            while(usedPositions.has(gridIdx)) gridIdx = (gridIdx + 1) % (cols * rows);
            usedPositions.add(gridIdx);

            this.targetY = minY + Math.floor(gridIdx / cols) * ((maxY - minY) / rows);
            this.x = minX + (gridIdx % cols) * ((maxX - minX) / cols);
            this.y = canvas.height;
        }

        explode() {
            this.status = 'exploded';
            for(let i=0; i<this.numTia; i++) {
                this.trails.push(new Trail((Math.PI*2/this.numTia)*i, this.hue));
            }
            updateGlobalZoom();
        }

        draw() {
            this.hue = (this.hue + 0.7) % 360;
            if(this.status === 'flying') {
                ctx.shadowBlur = 15; ctx.shadowColor = `hsl(${this.hue},100%,50%)`;
                ctx.fillStyle = 'white';
                ctx.beginPath(); ctx.arc(this.x, this.y, 5, 0, Math.PI*2); ctx.fill();
                this.y -= this.speed;
                if(this.y <= this.targetY) this.explode();
            } else {
                // Tâm sáng rực
                ctx.shadowBlur = 20; ctx.shadowColor = `hsl(${this.hue},100%,50%)`;
                let grad = ctx.createRadialGradient(this.x, this.y, 0, this.x, this.y, 15);
                grad.addColorStop(0, 'white'); grad.addColorStop(1, 'transparent');
                ctx.fillStyle = grad;
                ctx.beginPath(); ctx.arc(this.x, this.y, 15, 0, Math.PI*2); ctx.fill();

                // 80 tia tròn đều
                this.trails.forEach((t, i) => {
                    ctx.strokeStyle = `hsla(${this.hue}, 100%, 75%, ${t.opacity})`;
                    ctx.lineWidth = 1.5;
                    ctx.beginPath(); ctx.moveTo(this.x, this.y);
                    let ex = this.x + Math.cos(t.angle) * t.length;
                    let ey = this.y + Math.sin(t.angle) * t.length;
                    ctx.quadraticCurveTo(this.x + Math.cos(t.angle + t.curve)*(t.length/2), this.y + Math.sin(t.angle + t.curve)*(t.length/2), ex, ey);
                    ctx.stroke();
                    if(!t.update()) this.trails[i] = new Trail((Math.PI*2/this.numTia)*i, this.hue);
                });
            }
        }
    }

    function updateGlobalZoom() {
        if(selectedF) return;
        const exp = fireworks.filter(f => f.status === 'exploded');
        if(!exp.length) return;
        let x1 = Math.min(...exp.map(f=>f.x))-150, x2 = Math.max(...exp.map(f=>f.x))+150;
        let y1 = Math.min(...exp.map(f=>f.y))-150, y2 = Math.max(...exp.map(f=>f.y))+150;
        camera.targetZoom = Math.min(canvas.width/(x2-x1), canvas.height/(y2-y1), 1);
        camera.targetX = canvas.width/2 - (x1+x2)/2;
        camera.targetY = canvas.height/2 - (y1+y2)/2;
    }

    // --- SỰ KIỆN ---
    document.getElementById('btn-start').onclick = () => {
        const data = {
            name: document.getElementById('name').value,
            sbd: document.getElementById('sbd').value,
            role: document.getElementById('role').value,
            wish: document.getElementById('wish').value
        };
        if(!data.name || !data.sbd || !data.wish) return alert("Điền đủ thông tin bạn ơi!");
        push(fwRef, data); // Gửi lên Firebase
        document.getElementById('ui-layer').style.display = 'none';
    };

    onChildAdded(fwRef, (snap) => {
        fireworks.push(new Firework(snap.val()));
    });

    canvas.addEventListener('click', (e) => {
        const mx = (e.clientX - canvas.width/2)/camera.zoom + canvas.width/2 - camera.x;
        const my = (e.clientY - canvas.height/2)/camera.zoom + canvas.height/2 - camera.y;
        fireworks.forEach(f => {
            if(Math.hypot(f.x - mx, f.y - my) < 50) {
                if(selectedF === f) {
                    selectedF = null; infoCard.style.display = 'none'; updateGlobalZoom();
                } else {
                    selectedF = f; camera.targetZoom = 2.5;
                    camera.targetX = canvas.width/2 - f.x; camera.targetY = canvas.height/2 - f.y;
                    infoCard.style.display = 'block';
                    infoCard.style.left = e.clientX + 'px'; infoCard.style.top = e.clientY + 'px';
                    infoCard.style.borderColor = `hsl(${f.hue},100%,70%)`;
                    infoCard.innerHTML = `<b>${f.data.name}</b><br><small>SBD: ${f.data.sbd}</small><p>${f.data.wish}</p>`;
                }
            }
        });
    });

    function animate() {
        ctx.fillStyle = '#00050a'; ctx.fillRect(0,0,canvas.width,canvas.height);
        camera.zoom += (camera.targetZoom - camera.zoom)*0.05;
        camera.x += (camera.targetX - camera.x)*0.05;
        camera.y += (camera.targetY - camera.y)*0.05;
        
        ctx.save();
        ctx.translate(canvas.width/2, canvas.height/2); ctx.scale(camera.zoom, camera.zoom);
        ctx.translate(-canvas.width/2 + camera.x, -canvas.height/2 + camera.y);
        
        ctx.fillStyle = 'white';
        stars.forEach(s => {
            s.x += s.vx; s.y += s.vy;
            if(s.x<0) s.x=canvas.width; if(s.x>canvas.width) s.x=0;
            ctx.fillRect(s.x, s.y, s.size, s.size);
        });

        fireworks.forEach(f => f.draw());
        ctx.restore();
        requestAnimationFrame(animate);
    }
    animate();
</script>
</body>
</html>
