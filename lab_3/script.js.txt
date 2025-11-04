// script.js
// تنفيذ الطلبات 1 → 31 من تمارين DOM

document.addEventListener('DOMContentLoaded', () => {
  // أسهل مراجع
  const title = document.getElementById('title');
  const paragraphs = Array.from(document.querySelectorAll('p'));
  const divs = Array.from(document.querySelectorAll('div'));
  const list = document.getElementById('list');
  const sampleImage = document.getElementById('sampleImage');
  const mainButton = document.getElementById('mainButton');
  const userInput = document.getElementById('userInput');
  const displayButton = document.getElementById('displayButton');
  const output = document.getElementById('output');

  // -------------------------
  // PART 1: Selecting & Styling (1 - 10)
  // 1) غيّر لون عنوان id="title" الى أحمر
  title.style.color = 'red';

  // 2) خلي background لكل <p> lightgray
  paragraphs.forEach(p => p.style.background = 'lightgray');

  // 3) غيّر نص العنوان
  title.textContent = 'Welcome to the DOM Lab!';

  // 4) اضف حواف سوداء لكل <div>
  divs.forEach(d => d.style.border = '1px solid black');

  // 5) كبّر حجم الخط لأول <h1>
  const firstH1 = document.querySelector('h1');
  if (firstH1) firstH1.style.fontSize = '36px';

  // 6) غيّر لون العناصر class="highlight" الى أزرق
  document.querySelectorAll('.highlight').forEach(el => el.style.color = 'blue');

  // 7) أضف class "active" لأول <div>
  const firstDiv = document.querySelector('div');
  if (firstDiv) firstDiv.classList.add('active');

  // 8) غيّر خلفية الـ body إلى lightblue
  document.body.style.background = 'lightblue';

  // 9) اضبط خط جميع الفقرات على Arial
  paragraphs.forEach(p => p.style.fontFamily = 'Arial, sans-serif');

  // 10) غيّر مصدر الصورة إلى صورة عشوائية من picsum
  sampleImage.src = 'https://picsum.photos/250/250?random=21';

  // -------------------------
  // PART 2: Creating & Appending (11 - 20)
  // 11) أنشئ <p> جديد وألصقه في body
  const createdP = document.createElement('p');
  createdP.textContent = 'This paragraph was created by script.';
  document.body.appendChild(createdP);

  // 12) أنشئ <li> جديد وأضفه إلى القائمة
  const newLi = document.createElement('li');
  newLi.textContent = 'Appended Item';
  if (list) list.appendChild(newLi);

  // 13) أنشئ زر "Click Me!" وألصقه داخل أول <div>
  const clickBtn = document.createElement('button');
  clickBtn.textContent = 'Click Me!';
  clickBtn.classList.add('small');
  if (firstDiv) firstDiv.appendChild(clickBtn);

  // 14) أنشئ <h2> ديناميكيًا وأدرجه قبل أول <p>
  const dynamicH2 = document.createElement('h2');
  dynamicH2.textContent = 'Inserted Heading';
  const firstParagraph = document.querySelector('p');
  if (firstParagraph) document.body.insertBefore(dynamicH2, firstParagraph);

  // 15) أنشئ صورة جديدة وحدد العرض والارتفاع
  const img2 = document.createElement('img');
  img2.src = 'https://picsum.photos/300/180?random=22';
  img2.width = 300;
  img2.height = 180;
  img2.alt = 'Random image 2';
  document.body.appendChild(img2);

  // 16) أضف 3 عناصر <li> جديدة باستخدام حلقة
  for (let i = 1; i <= 3; i++) {
    const li = document.createElement('li');
    li.textContent = `Loop Item ${i}`;
    if (list) list.appendChild(li);
  }

  // 17) أنشئ <div class="card"> مع نص داخله
  const card = document.createElement('div');
  card.className = 'card';
  card.textContent = 'This is a dynamically created card.';
  document.body.appendChild(card);

  // 18) ألصق فقرة تحتوي الاسم
  const nameP = document.createElement('p');
  nameP.textContent = 'Created by Mahmoud Arafa';
  document.body.appendChild(nameP);

  // 19) أضف <span>[Edited]</span> داخل كل <p>
  document.querySelectorAll('p').forEach(p => {
    const span = document.createElement('span');
    span.textContent = ' [Edited]';
    p.appendChild(span);
  });

  // 20) إزالة آخر طفل من <ul>
  if (list && list.lastElementChild) {
    list.removeChild(list.lastElementChild);
  }

  // -------------------------
  // PART 3: Event Handling (21 - 30)
  // 21) حدث click يظهر alert (ربط بالزر الرئيسي)
  if (mainButton) {
    mainButton.addEventListener('click', () => {
      alert('Main button clicked!');
    });
  }

  // 22) عند الضغط على div#container تغيّر الخلفية
  const container = document.getElementById('container');
  if (container) {
    container.addEventListener('click', () => {
      container.style.background = 'lightgreen';
    });
  }

  // 23) عند المرور على <p> اجعله bold
  // 24) عند ترك الماوس أزل الخط العريض
  document.querySelectorAll('p').forEach(p => {
    p.addEventListener('mouseover', () => p.style.fontWeight = '700');
    p.addEventListener('mouseleave', () => p.style.fontWeight = '400');
  });

  // 25) إضافة زر لإخفاء الصورة
  const hideBtn = document.createElement('button');
  hideBtn.textContent = 'Hide Image';
  hideBtn.classList.add('small');
  hideBtn.addEventListener('click', () => sampleImage.classList.add('hidden'));
  document.body.appendChild(hideBtn);

  // 26) زر لإظهار الصورة
  const showBtn = document.createElement('button');
  showBtn.textContent = 'Show Image';
  showBtn.classList.add('small');
  showBtn.addEventListener('click', () => sampleImage.classList.remove('hidden'));
  document.body.appendChild(showBtn);

  // 27) زر عدّاد يزداد عند كل ضغطة
  let counter = 0;
  const counterBtn = document.createElement('button');
  counterBtn.textContent = 'Count: 0';
  counterBtn.addEventListener('click', () => {
    counter++;
    counterBtn.textContent = `Count: ${counter}`;
  });
  document.body.appendChild(counterBtn);

  // 28) عرض نص المربع عند الضغط على displayButton
  if (displayButton) {
    displayButton.addEventListener('click', () => {
      const val = userInput.value || '';
      output.textContent = val;
    });
  }

  // 29) زر يغيّر لون الخلفية بشكل عشوائي
  const randomBgBtn = document.createElement('button');
  randomBgBtn.textContent = 'Random BG';
  randomBgBtn.classList.add('small');
  randomBgBtn.addEventListener('click', () => {
    const h = Math.floor(Math.random() * 360);
    document.body.style.background = `hsl(${h} 70% 90%)`;
  });
  document.body.appendChild(randomBgBtn);

  // 30) عرض أي مفتاح تم الضغط عليه
  document.addEventListener('keydown', (e) => {
    output.textContent = `Key pressed: ${e.key}`;
  });

  // -------------------------
  // PART 4: Modifying & Traversing (31)
  // 31) غيّر نص أول <li>
  const firstLi = document.querySelector('#list li');
  if (firstLi) firstLi.textContent = 'First Item (Edited)';
});
