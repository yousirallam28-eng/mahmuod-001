<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>إدارة مصروفات المنزل</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --card: #ffffff;
      --primary: #15803d;
      --primary-hover: #166534;
      --danger: #dc2626;
      --income: #0284c7;
      --text: #1f2937;
      --muted: #6b7280;
      --border: #e5e7eb;
    }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
    }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      padding: 20px;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      margin-bottom: 24px;
    }

    header h1 {
      margin: 0 0 6px;
      font-size: 1.8rem;
      color: #111827;
    }

    header p {
      margin: 0;
      color: var(--muted);
    }

    .summary-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
      margin-bottom: 24px;
    }

    .stat-card {
      background: var(--card);
      padding: 20px;
      border-radius: 14px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
      border-right: 5px solid var(--primary);
    }

    .stat-card.expense { border-right-color: var(--danger); }
    .stat-card.income { border-right-color: var(--income); }

    .stat-card span {
      display: block;
      font-size: 0.9rem;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .stat-card strong {
      font-size: 1.5rem;
    }

    .card {
      background: var(--card);
      padding: 22px;
      border-radius: 14px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.04);
      margin-bottom: 20px;
    }

    .card h2 {
      margin-top: 0;
      font-size: 1.2rem;
      margin-bottom: 16px;
    }

    form {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 12px;
    }

    input, select, button {
      padding: 11px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      font-size: 0.95rem;
    }

    input:focus, select:focus {
      outline: 2px solid var(--primary);
      border-color: transparent;
    }

    button.btn-add {
      background: var(--primary);
      color: #fff;
      border: none;
      font-weight: 600;
      cursor: pointer;
    }

    button.btn-add:hover {
      background: var(--primary-hover);
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }

    .toolbar-actions {
      display: flex;
      gap: 8px;
    }

    .btn-secondary {
      background: #f3f4f6;
      color: var(--text);
      cursor: pointer;
      font-size: 0.85rem;
    }

    .btn-danger-outline {
      background: #fef2f2;
      color: var(--danger);
      border-color: #fecaca;
      cursor: pointer;
      font-size: 0.85rem;
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    th, td {
      padding: 12px 10px;
      text-align: right;
      border-bottom: 1px solid var(--border);
      font-size: 0.95rem;
    }

    th {
      color: var(--muted);
      font-weight: 600;
      background: #f9fafb;
    }

    .badge {
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
    }

    .badge-expense {
      background: #fee2e2;
      color: var(--danger);
    }

    .badge-income {
      background: #e0f2fe;
      color: var(--income);
    }

    .delete-btn {
      background: none;
      border: none;
      color: var(--danger);
      cursor: pointer;
      font-weight: bold;
      padding: 4px 8px;
    }

    .empty-msg {
      text-align: center;
      color: var(--muted);
      padding: 24px 0;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>إدارة مصروفات المنزل</h1>
      <p>سجّل الدخل والمصروفات اليومية وتابع الميزانية بسهولة</p>
    </header>

    <!-- بطاقات الملخص -->
    <section class="summary-grid">
      <div class="stat-card">
        <span>الرصيد المتبقي</span>
        <strong id="balance">0 ج.م</strong>
      </div>
      <div class="stat-card income">
        <span>إجمالي الدخل</span>
        <strong id="total-income">0 ج.م</strong>
      </div>
      <div class="stat-card expense">
        <span>إجمالي المصروفات</span>
        <strong id="total-expense">0 ج.م</strong>
      </div>
    </section>

    <!-- نموذج إضافة عملية -->
    <section class="card">
      <h2>إضافة عملية جديدة</h2>
      <form id="transaction-form">
        <input type="text" id="title" placeholder="الوصف (مثال: مشتريات السوبرماركت)" required />
        <input type="number" id="amount" placeholder="المبلغ" min="1" step="0.01" required />
        <select id="type">
          <option value="expense">مصروف (-)</option>
          <option value="income">دخل / ميزانية (+)</option>
        </select>
        <select id="category">
          <option value="طعام وبقالة">طعام وبقالة</option>
          <option value="فواتير وكهرباء">فواتير وكهرباء</option>
          <option value="إيجار وصيانة">إيجار وصيانة</option>
          <option value="صحة وأدوية">صحة وأدوية</option>
          <option value="تعليم ودروس">تعليم ودروس</option>
          <option value="مواصلات">مواصلات</option>
          <option value="راتب / دخل">راتب / دخل</option>
          <option value="أخرى">أخرى</option>
        </select>
        <input type="date" id="date" required />
        <button type="submit" class="btn-add">إضافة</button>
      </form>
    </section>

    <!-- جدول العمليات -->
    <section class="card">
      <div class="toolbar">
        <h2 style="margin:0;">سجل العمليات</h2>
        <div class="toolbar-actions">
          <select id="filter-category">
            <option value="all">كل الفئات</option>
            <option value="طعام وبقالة">طعام وبقالة</option>
            <option value="فواتير وكهرباء">فواتير وكهرباء</option>
            <option value="إيجار وصيانة">إيجار وصيانة</option>
            <option value="صحة وأدوية">صحة وأدوية</option>
            <option value="تعليم ودروس">تعليم ودروس</option>
            <option value="مواصلات">مواصلات</option>
            <option value="راتب / دخل">راتب / دخل</option>
            <option value="أخرى">أخرى</option>
          </select>
          <button type="button" class="btn-secondary" id="export-btn">تصدير Excel (CSV)</button>
          <button type="button" class="btn-danger-outline" id="clear-btn">مسح الكل</button>
        </div>
      </div>

      <div style="overflow-x:auto;">
        <table>
          <thead>
            <tr>
              <th>التاريخ</th>
              <th>الوصف</th>
              <th>الفئة</th>
              <th>النوع</th>
              <th>المبلغ</th>
              <th>حذف</th>
            </tr>
          </thead>
          <tbody id="transactions-list"></tbody>
        </table>
      </div>
      <div id="empty-state" class="empty-msg">لا توجد عمليات مسجلة بعد. ابدأ بإضافة أول عملية من الأعلى.</div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = 'home_expenses_data_v1';
    let transactions = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];

    const form = document.getElementById('transaction-form');
    const listEl = document.getElementById('transactions-list');
    const emptyStateEl = document.getElementById('empty-state');
    const filterEl = document.getElementById('filter-category');
    const dateInput = document.getElementById('date');

    // تعيين تاريخ اليوم افتراضياً
    dateInput.valueAsDate = new Date();

    function saveData() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(transactions));
    }

    function formatCurrency(num) {
      return Number(num).toLocaleString('ar-EG', { minimumFractionDigits: 0, maximumFractionDigits: 2 }) + ' ج.م';
    }

    function render() {
      const selectedCategory = filterEl.value;
      const filtered = selectedCategory === 'all'
        ? transactions
        : transactions.filter(item => item.category === selectedCategory);

      // حساب الإجماليات
      let income = 0;
      let expense = 0;
      transactions.forEach(t => {
        if (t.type === 'income') income += t.amount;
        else expense += t.amount;
      });

      document.getElementById('total-income').textContent = formatCurrency(income);
      document.getElementById('total-expense').textContent = formatCurrency(expense);
      document.getElementById('balance').textContent = formatCurrency(income - expense);

      // عرض الصفوف
      listEl.innerHTML = '';
      if (filtered.length === 0) {
        emptyStateEl.style.display = 'block';
        return;
      }
      emptyStateEl.style.display = 'none';

      filtered
        .slice()
        .sort((a, b) => new Date(b.date) - new Date(a.date))
        .forEach(item => {
          const tr = document.createElement('tr');
          tr.innerHTML = `
            <td>${item.date}</td>
            <td>${escapeHtml(item.title)}</td>
            <td>${item.category}</td>
            <td>
              <span class="badge ${item.type === 'income' ? 'badge-income' : 'badge-expense'}">
                ${item.type === 'income' ? 'دخل' : 'مصروف'}
              </span>
            </td>
            <td style="font-weight:600;">${formatCurrency(item.amount)}</td>
            <td><button class="delete-btn" onclick="deleteTransaction(${item.id})" title="حذف">✕</button></td>
          `;
          listEl.appendChild(tr);
        });
    }

    function escapeHtml(text) {
      const div = document.createElement('div');
      div.textContent = text;
      return div.innerHTML;
    }

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      const title = document.getElementById('title').value.trim();
      const amount = parseFloat(document.getElementById('amount').value);
      const type = document.getElementById('type').value;
      const category = document.getElementById('category').value;
      const date = dateInput.value;

      if (!title || isNaN(amount) || amount <= 0) return;

      transactions.push({
        id: Date.now(),
        title,
        amount,
        type,
        category,
        date
      });

      saveData();
      render();
      form.reset();
      dateInput.valueAsDate = new Date();
    });

    window.deleteTransaction = function(id) {
      transactions = transactions.filter(t => t.id !== id);
      saveData();
      render();
    };

    filterEl.addEventListener('change', render);

    document.getElementById('clear-btn').addEventListener('click', () => {
      if (transactions.length === 0) return;
      if (confirm('هل أنت متأكد من حذف جميع السجلات؟')) {
        transactions = [];
        saveData();
        render();
      }
    });

    document.getElementById('export-btn').addEventListener('click', () => {
      if (transactions.length === 0) {
        alert('لا توجد بيانات لتصديرها.');
        return;
      }
      const headers = ['التاريخ', 'الوصف', 'الفئة', 'النوع', 'المبلغ'];
      const rows = transactions.map(t => [
        t.date,
        `"${t.title.replace(/"/g, '""')}"`,
        t.category,
        t.type === 'income' ? 'دخل' : 'مصروف',
        t.amount
      ]);
      const csvContent = '\uFEFF' + [headers.join(','), ...rows.map(r => r.join(','))].join('\n');
      const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.download = 'مصروفات_المنزل.csv';
      link.click();
      URL.revokeObjectURL(url);
    });

    render();
  </script>
</body>
</html>
