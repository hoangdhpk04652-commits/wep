<!DOCTYPE html>
<html lang="vi" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EcoFuture | Nền tảng sống xanh toàn diện</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Plus Jakarta Sans', sans-serif; }
        .glass { background: rgba(255, 255, 255, 0.7); backdrop-filter: blur(12px); border: 1px solid rgba(255,255,255,0.3); }
        .hero-gradient { background: linear-gradient(135deg, #059669 0%, #065f46 100%); }
        .transition-all { transition: all 0.3s ease; }
    </style>
</head>
<body class="bg-slate-50 text-slate-800">

    <nav class="fixed w-full z-50 glass shadow-sm">
        <div class="max-w-7xl mx-auto px-4 h-16 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <div class="w-10 h-10 bg-emerald-600 rounded-xl flex items-center justify-center text-white font-bold text-lg">EF</div>
                <span class="font-bold text-xl tracking-tight hidden sm:block">EcoFuture</span>
            </div>
            <div class="flex items-center space-x-4 md:space-x-6 text-sm font-semibold text-slate-600">
                <a href="#marketplace" class="hover:text-emerald-600">Trao đổi</a>
                <a href="#map" class="hover:text-emerald-600">Bản đồ</a>
                <a href="#challenges" class="hover:text-emerald-600">Thử thách</a>
                <a href="#volunteer" class="hover:text-emerald-600">Tình nguyện</a>
            </div>
        </div>
    </nav>

    <header id="home" class="hero-gradient text-white pt-32 pb-24 px-4">
        <div class="max-w-4xl mx-auto text-center">
            <h1 class="text-4xl md:text-6xl font-bold mb-6">Tương lai xanh bắt đầu từ hành động nhỏ.</h1>
            <p class="text-emerald-100 text-lg md:text-xl mb-10">Cộng đồng chia sẻ tài nguyên và kiến tạo lối sống bền vững.</p>
        </div>
    </header>

    <main class="max-w-7xl mx-auto px-4 py-16 space-y-24">
        
        <section id="marketplace">
            <div class="flex justify-between items-end mb-10">
                <div>
                    <h2 class="text-3xl font-bold mb-2">Trao đổi Đồ cũ</h2>
                    <p class="text-slate-500">Cho đi để nhận lại, tái sử dụng để bảo vệ môi trường.</p>
                </div>
                <button onclick="openModal('modal-add-item')" class="bg-emerald-600 text-white px-6 py-3 rounded-xl hover:bg-emerald-700 font-semibold shadow-lg shadow-emerald-200">+ Đăng đồ</button>
            </div>
            <div id="marketplace-grid" class="grid md:grid-cols-3 gap-8"></div>
        </section>

        <section id="map" class="grid md:grid-cols-2 gap-12">
            <div>
                <h2 class="text-3xl font-bold mb-4">Bản đồ xanh</h2>
                <p class="text-slate-500 mb-6">Báo cáo điểm rác thải hoặc khu vực cần xử lý trong cộng đồng.</p>
                <div class="bg-white p-6 rounded-3xl border shadow-sm space-y-4">
                    <input type="text" id="report-loc" placeholder="Địa chỉ cụ thể..." class="w-full p-4 border rounded-xl bg-slate-50">
                    <button onclick="submitReport()" class="w-full bg-emerald-600 text-white p-4 rounded-xl hover:bg-emerald-700 font-bold">Gửi báo cáo</button>
                </div>
            </div>
            <div class="bg-slate-900 rounded-3xl p-8 text-white overflow-y-auto max-h-[400px]">
                <h3 class="font-bold text-xl mb-6">Điểm cần xử lý</h3>
                <div id="reports-container" class="space-y-4"></div>
            </div>
        </section>

        <section id="challenges" class="bg-emerald-600 rounded-3xl p-12 text-white">
            <h2 class="text-3xl font-bold mb-8 text-center">Thử thách 365 ngày sống xanh</h2>
            <div class="max-w-xl mx-auto bg-emerald-700 p-8 rounded-2xl">
                <div class="flex justify-between mb-4">
                    <span id="day-counter">Ngày 0/365</span>
                    <span id="percent-text">0%</span>
                </div>
                <div class="w-full bg-emerald-900 h-4 rounded-full mb-8 overflow-hidden">
                    <div id="progress-bar" class="bg-white h-4 rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
                <button onclick="updateProgress()" class="w-full bg-white text-emerald-700 py-3 rounded-xl font-bold hover:bg-emerald-50">Đánh dấu hôm nay</button>
            </div>
        </section>

        <section id="volunteer">
            <div class="flex justify-between items-center mb-10">
                <h2 class="text-3xl font-bold">Dự án Tình nguyện</h2>
                <button onclick="openModal('modal-add-volunteer')" class="bg-slate-800 text-white px-6 py-3 rounded-xl font-bold hover:bg-slate-900">Admin: Thêm dự án</button>
            </div>
            <div id="volunteer-grid" class="grid md:grid-cols-2 gap-8"></div>
        </section>
    </main>

    <div id="modal-add-item" class="fixed inset-0 bg-black/50 hidden items-center justify-center p-4 z-[100]">
        <div class="bg-white p-8 rounded-3xl max-w-sm w-full shadow-2xl">
            <h3 class="text-xl font-bold mb-6">Đăng vật phẩm</h3>
            <input type="text" id="item-name" placeholder="Tên vật phẩm..." class="w-full p-3 border rounded-xl mb-4">
            <button onclick="addItem()" class="w-full bg-emerald-600 text-white py-3 rounded-xl font-bold">Đăng tin</button>
            <button onclick="closeModal('modal-add-item')" class="w-full mt-3 text-slate-500">Hủy</button>
        </div>
    </div>

    <div id="modal-add-volunteer" class="fixed inset-0 bg-black/50 hidden items-center justify-center p-4 z-[100]">
        <div class="bg-white p-8 rounded-3xl max-w-md w-full shadow-2xl">
            <h3 class="text-xl font-bold mb-6">Admin: Tạo dự án mới</h3>
            <input type="text" id="project-title" placeholder="Tên dự án" class="w-full p-3 border rounded-xl mb-4">
            <input type="text" id="project-loc" placeholder="Địa điểm" class="w-full p-3 border rounded-xl mb-4">
            <textarea id="project-desc" placeholder="Mô tả dự án..." class="w-full p-3 border rounded-xl mb-4 h-24"></textarea>
            <button onclick="addVolunteerProject()" class="w-full bg-emerald-600 text-white py-3 rounded-xl font-bold">Đăng dự án</button>
            <button onclick="closeModal('modal-add-volunteer')" class="w-full mt-3 text-slate-500">Hủy</button>
        </div>
    </div>

    <div id="modal-register-volunteer" class="fixed inset-0 bg-black/50 hidden items-center justify-center p-4 z-[100]">
        <div class="bg-white p-8 rounded-3xl max-w-sm w-full shadow-2xl">
            <h3 class="text-xl font-bold mb-6">Đăng ký tham gia</h3>
            <input type="text" id="user-name" placeholder="Họ và tên..." class="w-full p-3 border rounded-xl mb-4">
            <input type="text" id="user-location" placeholder="Tỉnh/Thành phố..." class="w-full p-3 border rounded-xl mb-4">
            <input type="hidden" id="reg-project-id">
            <button onclick="registerVolunteer()" class="w-full bg-emerald-600 text-white py-3 rounded-xl font-bold">Xác nhận</button>
            <button onclick="closeModal('modal-register-volunteer')" class="w-full mt-3 text-slate-500">Hủy</button>
        </div>
    </div>

    <div id="toast-container" class="fixed bottom-5 right-5 flex flex-col gap-2 z-[200]"></div>

    <script>
        // Initialization with fallback
        let state;
        try {
            const savedState = localStorage.getItem('ecoData');
            state = savedState ? JSON.parse(savedState) : {
                items: [{name: 'Sách giáo khoa cũ', user: 'Admin'}],
                reports: [{loc: 'Công viên trung tâm', date: '12/07/2026'}],
                days: 0,
                volunteers: [{id: 1, title: 'Trồng cây xanh', loc: 'Công viên Gia Định', desc: 'Trồng 100 cây xanh mới', participants: []}]
            };
        } catch (e) {
            state = { items: [], reports: [], days: 0, volunteers: [] };
        }

        function saveData() { 
            localStorage.setItem('ecoData', JSON.stringify(state)); 
            render(); 
        }

        function showToast(msg) {
            const toast = document.createElement('div');
            toast.className = "bg-slate-800 text-white px-6 py-3 rounded-xl shadow-lg animate-fade-in";
            toast.textContent = msg;
            document.getElementById('toast-container').appendChild(toast);
            setTimeout(() => toast.remove(), 3000);
        }

        function openModal(id) { document.getElementById(id).classList.remove('hidden'); document.getElementById(id).classList.add('flex'); }
        function closeModal(id) { document.getElementById(id).classList.add('hidden'); document.getElementById(id).classList.remove('flex'); }

        // Logic functions
        function addItem() {
            const name = document.getElementById('item-name').value.trim();
            if(!name) return showToast("Vui lòng nhập tên vật phẩm!");
            state.items.push({name, user: 'Bạn'});
            document.getElementById('item-name').value = '';
            closeModal('modal-add-item');
            saveData();
            showToast("Đã đăng vật phẩm thành công!");
        }

        function submitReport() {
            const loc = document.getElementById('report-loc').value.trim();
            if(!loc) return showToast("Vui lòng nhập địa chỉ!");
            state.reports.push({loc, date: new Date().toLocaleDateString()});
            document.getElementById('report-loc').value = '';
            saveData();
            showToast("Đã gửi báo cáo!");
        }

        function updateProgress() {
            if(state.days < 365) state.days++;
            saveData();
            showToast("Tiến trình đã được cập nhật!");
        }

        function addVolunteerProject() {
            const title = document.getElementById('project-title').value.trim();
            const loc = document.getElementById('project-loc').value.trim();
            const desc = document.getElementById('project-desc').value.trim();
            if(!title || !loc) return showToast("Vui lòng nhập đủ thông tin dự án!");
            state.volunteers.push({id: Date.now(), title, loc, desc, participants: []});
            document.getElementById('project-title').value = '';
            document.getElementById('project-loc').value = '';
            document.getElementById('project-desc').value = '';
            closeModal('modal-add-volunteer');
            saveData();
            showToast("Dự án mới đã được đăng!");
        }

        function openRegister(id) {
            document.getElementById('reg-project-id').value = id;
            openModal('modal-register-volunteer');
        }

        function registerVolunteer() {
            const id = parseInt(document.getElementById('reg-project-id').value);
            const name = document.getElementById('user-name').value.trim();
            const location = document.getElementById('user-location').value.trim();
            if(!name || !location) return showToast("Vui lòng nhập đầy đủ thông tin!");
            const vol = state.volunteers.find(v => v.id === id);
            if(vol) {
                vol.participants.push({name, location});
                saveData();
                showToast("Đăng ký thành công!");
            }
            document.getElementById('user-name').value = '';
            document.getElementById('user-location').value = '';
            closeModal('modal-register-volunteer');
        }

        // Render function
        function render() {
            const grid = document.getElementById('marketplace-grid');
            grid.innerHTML = state.items.length > 0 ? state.items.map(item => `
                <div class="bg-white p-6 rounded-3xl border shadow-sm hover:shadow-md transition-all">
                    <h4 class="font-bold text-lg mb-2">${item.name}</h4>
                    <p class="text-sm text-slate-500 mb-4">Đăng bởi: ${item.user}</p>
                    <button class="w-full border border-emerald-600 text-emerald-600 py-2 rounded-lg hover:bg-emerald-50 transition-all">Liên hệ</button>
                </div>
            `).join('') : '<p class="col-span-3 text-center text-slate-400">Chưa có vật phẩm nào được đăng.</p>';

            document.getElementById('reports-container').innerHTML = state.reports.length > 0 ? state.reports.map(r => `
                <div class="bg-slate-800 border border-slate-700 p-4 rounded-xl flex justify-between items-center">
                    <span class="text-sm">📍 ${r.loc}</span>
                    <span class="text-slate-400 text-xs">${r.date}</span>
                </div>
            `).join('') : '<p class="text-slate-500 text-center">Chưa có báo cáo nào.</p>';

            const prog = Math.min((state.days / 365) * 100, 100);
            document.getElementById('progress-bar').style.width = prog + '%';
            document.getElementById('day-counter').textContent = `Ngày ${state.days}/365`;
            document.getElementById('percent-text').textContent = Math.round(prog) + '%';

            document.getElementById('volunteer-grid').innerHTML = state.volunteers.length > 0 ? state.volunteers.map(v => `
                <div class="bg-white p-8 rounded-3xl shadow-sm border hover:shadow-lg transition-all">
                    <h4 class="font-bold text-xl mb-2">${v.title}</h4>
                    <p class="text-emerald-700 text-sm font-medium mb-4">📍 ${v.loc}</p>
                    <p class="text-slate-600 text-sm mb-6">${v.desc}</p>
                    <div class="mb-6">
                        <h5 class="text-sm font-bold text-slate-800 border-b pb-2 mb-3">Danh sách tình nguyện viên (${v.participants.length}):</h5>
                        <ul class="mt-3 space-y-2 max-h-32 overflow-y-auto">
                            ${v.participants.length > 0 ? v.participants.map(p => `
                                <li class="text-xs bg-slate-50 p-2 rounded-lg flex justify-between items-center border">
                                    <span>${p.name}</span>
                                    <span class="text-emerald-700 font-semibold">${p.location}</span>
                                </li>
                            `).join('') : '<li class="text-xs text-slate-400 italic">Chưa có ai đăng ký.</li>'}
                        </ul>
                    </div>
                    <button onclick="openRegister(${v.id})" class="w-full bg-emerald-600 text-white py-3 rounded-xl font-bold hover:bg-emerald-700 transition-all">Tham gia ngay</button>
                </div>
            `).join('') : '<p class="col-span-2 text-center text-slate-400 py-12">Chưa có dự án tình nguyện nào.</p>';
        }

        render();
    </script>
</body>
</html>
