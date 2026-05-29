<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FixSoftRepair - نظام إدارة الصيانة والمبيعات</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="bg-gray-50 text-gray-800 font-sans">

    <div class="flex h-screen overflow-hidden">
        
        <div class="w-64 bg-blue-900 text-white flex flex-col hidden md:flex">
            <div class="p-5 text-2xl font-bold text-center border-b border-blue-800 flex items-center justify-center gap-2">
                <i class="fa-solid fa-screwdriver-wrench text-blue-400"></i>
                <span>FixSoft</span>
            </div>
            <nav class="flex-1 p-4 space-y-2">
                <button onclick="switchTab('dashboard')" class="tab-btn w-full flex items-center gap-3 px-4 py-3 bg-blue-800 rounded-lg text-right font-medium transition">
                    <i class="fa-solid fa-chart-pie w-5 text-blue-400"></i> لوحة التحكم
                </button>
                <button onclick="switchTab('repairs')" class="tab-btn w-full flex items-center gap-3 px-4 py-3 hover:bg-blue-800 rounded-lg text-right font-medium transition">
                    <i class="fa-solid fa-laptop-medical w-5 text-blue-400"></i> قسم الصيانة
                </button>
                <button onclick="switchTab('pos')" class="tab-btn w-full flex items-center gap-3 px-4 py-3 hover:bg-blue-800 rounded-lg text-right font-medium transition">
                    <i class="fa-solid fa-cash-register w-5 text-blue-400"></i> نقطة البيع POS
                </button>
            </nav>
            <div class="p-4 border-t border-blue-800 text-xs text-center text-blue-300">
                FixSoftRepair &copy; 2026
            </div>
        </div>

        <div class="flex-1 flex flex-col overflow-y-auto">
            
            <header class="bg-white shadow px-6 py-4 flex justify-between items-center border-b">
                <h1 id="page-title" class="text-xl font-bold text-gray-800">لوحة التحكم</h1>
                <div class="flex items-center gap-4">
                    <span class="text-sm bg-green-100 text-green-800 px-3 py-1 rounded-full font-medium">الوضع المتصل الآمن</span>
                    <div class="w-10 h-10 rounded-full bg-blue-600 text-white flex items-center justify-center font-bold">M</div>
                </div>
            </header>

            <main class="p-6 flex-1">
                
                <div id="tab-dashboard" class="tab-content space-y-6">
                    <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
                        <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100 flex items-center justify-between">
                            <div>
                                <p class="text-sm text-gray-500 font-medium">إصلاحات اليوم</p>
                                <p class="text-2xl font-bold mt-1 text-gray-900" id="stat-repairs">3</p>
                            </div>
                            <div class="p-3 bg-blue-100 text-blue-600 rounded-lg"><i class="fa-solid fa-wrench text-xl"></i></div>
                        </div>
                        <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100 flex items-center justify-between">
                            <div>
                                <p class="text-sm text-gray-500 font-medium">مداخيل اليوم</p>
                                <p class="text-2xl font-bold mt-1 text-gray-900">4,500 DA</p>
                            </div>
                            <div class="p-3 bg-green-100 text-green-600 rounded-lg"><i class="fa-solid fa-money-bill-wave text-xl"></i></div>
                        </div>
                        <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100 flex items-center justify-between">
                            <div>
                                <p class="text-sm text-gray-500 font-medium">الربح الصافي</p>
                                <p class="text-2xl font-bold mt-1 text-green-600">1,997 DA</p>
                            </div>
                            <div class="p-3 bg-emerald-100 text-emerald-600 rounded-lg"><i class="fa-solid fa-chart-line text-xl"></i></div>
                        </div>
                        <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100 flex items-center justify-between">
                            <div>
                                <p class="text-sm text-gray-500 font-medium">القطع بالمخزن</p>
                                <p class="text-2xl font-bold mt-1 text-gray-900">19 قطعة</p>
                            </div>
                            <div class="p-3 bg-yellow-100 text-yellow-600 rounded-lg"><i class="fa-solid fa-box text-xl"></i></div>
                        </div>
                    </div>
                </div>

                <div id="tab-repairs" class="tab-content hidden space-y-6">
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
                        <h2 class="text-lg font-bold mb-4 flex items-center gap-2 text-blue-900"><i class="fa-solid fa-plus-circle"></i> إضافة عملية صيانة جديدة</h2>
                        <form id="repair-form" onsubmit="addRepair(event)" class="grid grid-cols-1 md:grid-cols-3 gap-4">
                            <input type="text" id="client-name" placeholder="اسم الزبون" class="p-3 border rounded-lg focus:outline-blue-500" required>
                            <input type="tel" id="client-phone" placeholder="رقم الهاتف" class="p-3 border rounded-lg focus:outline-blue-500" required>
                            <input type="text" id="device-name" placeholder="نوع الجهاز (مثال: iPhone 12 Pro)" class="p-3 border rounded-lg focus:outline-blue-500" required>
                            <input type="text" id="issue" placeholder="العطل الملاحظ" class="p-3 border rounded-lg md:col-span-2 focus:outline-blue-500" required>
                            <input type="number" id="cost" placeholder="التكلفة الإجمالية (DA)" class="p-3 border rounded-lg focus:outline-blue-500" required>
                            <button type="submit" class="md:col-span-3 bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-6 rounded-lg transition shadow-md">تسجيل وترحيل العملية فوراً</button>
                        </form>
                    </div>

                    <div class="bg-white rounded-xl shadow-sm border overflow-hidden">
                        <div class="p-4 bg-gray-50 border-b font-bold text-gray-700">جدول متابعة الصيانة الحالية</div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-right border-collapse">
                                <thead class="bg-gray-100 text-gray-600 text-sm">
                                    <tr>
                                        <th class="p-4">الزبون</th>
                                        <th class="p-4">الجهاز</th>
                                        <th class="p-4">العطل</th>
                                        <th class="p-4">التكلفة</th>
                                        <th class="p-4">الحالة</th>
                                    </tr>
                                </thead>
                                <tbody id="repairs-table-body" class="divide-y text-sm">
                                    <tr>
                                        <td class="p-4 font-medium">Bilel</td>
                                        <td class="p-4">EPSON L8050</td>
                                        <td class="p-4">Diagnostic</td>
                                        <td class="p-4 font-bold">1,100 DA</td>
                                        <td class="p-4"><span class="bg-yellow-100 text-yellow-800 px-2 py-1 rounded text-xs">قيد الإصلاح</span></td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <div id="tab-pos" class="tab-content hidden grid grid-cols-1 md:grid-cols-3 gap-6">
                    <div class="md:col-span-2 bg-white p-6 rounded-xl shadow-sm border grid grid-cols-2 md:grid-cols-3 gap-4 h-fit">
                        <div onclick="addToCart('شاشة iPhone 11', 8500)" class="border p-4 rounded-xl text-center cursor-pointer hover:border-blue-500 transition hover:shadow-sm bg-slate-50">
                            <i class="fa-solid fa-mobile-screen text-3xl text-blue-600 mb-2"></i>
                            <p class="font-bold text-sm">شاشة iPhone 11</p>
                            <p class="text-xs text-green-600 font-bold mt-1">8,500 DA</p>
                        </div>
                        <div onclick="addToCart('بطارية S20 Ultra', 4500)" class="border p-4 rounded-xl text-center cursor-pointer hover:border-blue-500 transition hover:shadow-sm bg-slate-50">
                            <i class="fa-solid fa-battery-three-quarters text-3xl text-blue-600 mb-2"></i>
                            <p class="font-bold text-sm">بطارية S20 Ultra</p>
                            <p class="text-xs text-green-600 font-bold mt-1">4,500 DA</p>
                        </div>
                        <div onclick="addToCart('شاحن أصلي 25W', 3000)" class="border p-4 rounded-xl text-center cursor-pointer hover:border-blue-500 transition hover:shadow-sm bg-slate-50">
                            <i class="fa-solid fa-bolt text-3xl text-blue-600 mb-2"></i>
                            <p class="font-bold text-sm">شاحن أصلي 25W</p>
                            <p class="text-xs text-green-600 font-bold mt-1">3,000 DA</p>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-sm border flex flex-col justify-between h-[450px]">
                        <div>
                            <h3 class="font-bold border-b pb-2 text-gray-700 flex items-center gap-2"><i class="fa-solid fa-receipt text-blue-600"></i> الفاتورة الحالية</h3>
                            <div id="cart-items" class="mt-4 space-y-2 max-h-60 overflow-y-auto text-sm">
                                <p class="text-gray-400 text-center py-8">السلة فارغة، اختر قطعاً من اليمين</p>
                            </div>
                        </div>
                        <div class="border-t pt-4">
                            <div class="flex justify-between font-bold text-lg mb-4">
                                <span>المجموع الإجمالي:</span>
                                <span id="cart-total" class="text-blue-600">0 DA</span>
                            </div>
                            <button onclick="checkout()" class="w-full bg-green-600 hover:bg-green-700 text-white font-bold py-3 rounded-lg shadow transition">تأكيد البيع وطباعة الفاتورة <i class="fa-solid fa-print mr-1"></i></button>
                        </div>
                    </div>
                </div>

            </main>
        </div>
    </div>

    <script>
        // التبديل بين الشاشات بسلاسة
        function switchTab(tabId) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
            document.getElementById('tab-' + tabId).classList.remove('hidden');
            
            // تحديث العنوان العلوي المباشر
            const titles = { 'dashboard': 'لوحة التحكم والمؤشرات', 'repairs': 'قسم الصيانة والمتابعة المباشرة', 'pos': 'نقطة البيع الفورية السريعة' };
            document.getElementById('page-title').innerText = titles[tabId];
        }

        // مصفوفة ديناميكية لحفظ بيانات الصيانة مؤقتاً
        let repairsCount = 1;
        function addRepair(e) {
            e.preventDefault();
            const client = document.getElementById('client-name').value;
            const device = document.getElementById('device-name').value;
            const issue = document.getElementById('issue').value;
            const cost = document.getElementById('cost').value;

            const tbody = document.getElementById('repairs-table-body');
            const row = `<tr>
                <td class="p-4 font-medium">${client}</td>
                <td class="p-4">${device}</td>
                <td class="p-4">${issue}</td>
                <td class="p-4 font-bold text-blue-900">${Number(cost).toLocaleString()} DA</td>
                <td class="p-4"><span class="bg-blue-100 text-blue-800 px-2 py-1 rounded text-xs">مستلم حديثاً</span></td>
            </tr>`;
            tbody.insertAdjacentHTML('afterbegin', row);
            
            // تحديث العداد في لوحة التحكم بشكل حي
            repairsCount++;
            document.getElementById('stat-repairs').innerText = repairsCount;
            document.getElementById('repair-form').reset();
            alert('تم تسجيل الجهاز بنجاح بنظام الفحص الرقمي!');
        }

        // منطق عمل نقطة البيع الفورية
        let cart = [];
        function addToCart(name, price) {
            cart.push({name, price});
            updateCartUI();
        }

        function updateCartUI() {
            const container = document.getElementById('cart-items');
            if(cart.length === 0) {
                container.innerHTML = `<p class="text-gray-400 text-center py-8">السلة فارغة، اختر قطعاً من اليمين</p>`;
                document.getElementById('cart-total').innerText = '0 DA';
                return;
            }
            container.innerHTML = cart.map(item => `
                <div class="flex justify-between items-center bg-gray-50 p-2 rounded">
                    <span>${item.name}</span>
                    <span class="font-bold">${item.price.toLocaleString()} DA</span>
                </div>
            `).join('');
            
            const total = cart.reduce((sum, item) => sum + item.price, 0);
            document.getElementById('cart-total').innerText = total.toLocaleString() + ' DA';
        }

        function checkout() {
            if(cart.length === 0) return alert('السلة فارغة حالياً!');
            alert('تم إصدار الفاتورة وتحديث المخزون المالي للمحل بنجاح!');
            cart = [];
            updateCartUI();
        }
    </script>
</body>
</html>
