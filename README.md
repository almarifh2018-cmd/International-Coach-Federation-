<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>الهيئة الدولية للمدربين</title>
    <style>
        /* أساسيات التنسيق */
        :root {
            --primary-color: #1a56db;
            --secondary-color: #0e3a9e;
            --accent-color: #ff9800;
            --light-color: #f3f4f6;
            --dark-color: #1f2937;
            --text-color: #333;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f9fafb;
            color: var(--text-color);
            line-height: 1.6;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        /* الترويسة */
        header {
            background-color: white;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }
        
        .logo {
            display: flex;
            align-items: center;
        }
        
        .logo img {
            height: 50px;
            margin-left: 10px;
        }
        
        .logo h1 {
            font-size: 1.5rem;
            color: var(--primary-color);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin: 0 10px;
        }
        
        nav ul li a {
            text-decoration: none;
            color: var(--dark-color);
            font-weight: 500;
            padding: 5px 10px;
            border-radius: 4px;
            transition: all 0.3s ease;
        }
        
        nav ul li a:hover {
            background-color: var(--light-color);
            color: var(--primary-color);
        }
        
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        /* الأقسام العامة */
        section {
            padding: 60px 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 40px;
        }
        
        .section-title h2 {
            font-size: 2rem;
            color: var(--primary-color);
            margin-bottom: 15px;
            position: relative;
            display: inline-block;
        }
        
        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 3px;
            background-color: var(--accent-color);
        }
        
        .section-title p {
            color: #666;
            max-width: 700px;
            margin: 0 auto;
        }
        
        /* الصفحة الرئيسية */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://via.placeholder.com/1500x800') no-repeat center center/cover;
            color: white;
            text-align: center;
            padding: 100px 0;
        }
        
        .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }
        
        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
        }
        
        .quick-links {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 30px;
        }
        
        .btn {
            display: inline-block;
            padding: 12px 25px;
            background-color: var(--primary-color);
            color: white;
            text-decoration: none;
            border-radius: 5px;
            font-weight: 500;
            transition: all 0.3s ease;
        }
        
        .btn:hover {
            background-color: var(--secondary-color);
            transform: translateY(-3px);
        }
        
        .btn-outline {
            background-color: transparent;
            border: 2px solid white;
        }
        
        .btn-outline:hover {
            background-color: white;
            color: var(--primary-color);
        }
        
        /* البطاقات */
        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }
        
        .card:hover {
            transform: translateY(-10px);
        }
        
        .card-img {
            height: 200px;
            overflow: hidden;
        }
        
        .card-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .card:hover .card-img img {
            transform: scale(1.1);
        }
        
        .card-content {
            padding: 20px;
        }
        
        .card h3 {
            margin-bottom: 15px;
            color: var(--primary-color);
        }
        
        /* النموذج */
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }
        
        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }
        
        textarea.form-control {
            min-height: 120px;
            resize: vertical;
        }
        
        /* الفوتر */
        footer {
            background-color: var(--dark-color);
            color: white;
            padding: 60px 0 20px;
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }
        
        .footer-column h3 {
            font-size: 1.2rem;
            margin-bottom: 20px;
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-column h3::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 2px;
            background-color: var(--accent-color);
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column ul li {
            margin-bottom: 10px;
        }
        
        .footer-column ul li a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s ease;
        }
        
        .footer-column ul li a:hover {
            color: white;
        }
        
        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 15px;
        }
        
        .social-links a {
            display: inline-block;
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            text-align: center;
            line-height: 40px;
            color: white;
            transition: all 0.3s ease;
        }
        
        .social-links a:hover {
            background-color: var(--primary-color);
            transform: translateY(-3px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.9rem;
            color: #ccc;
        }
        
        /* التجاوب */
        @media (max-width: 992px) {
            nav ul {
                display: none;
                position: absolute;
                top: 80px;
                left: 0;
                right: 0;
                background-color: white;
                flex-direction: column;
                padding: 20px;
                box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
            }
            
            nav ul.show {
                display: flex;
            }
            
            nav ul li {
                margin: 10px 0;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            .hero h2 {
                font-size: 2rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- الترويسة -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI1MCIgaGVpZ2h0PSI1MCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJub25lIiBzdHJva2U9IiMxYTU2ZGIiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMkwydCAxMGgxMHYxMkwyMiAxMiIvPjwvc3ZnPg==" alt="شعار الهيئة">
                    <h1>الهيئة الدولية للمدربين</h1>
                </div>
                <nav>
                    <button class="mobile-menu-btn">☰</button>
                    <ul id="menu">
                        <li><a href="#home">الرئيسية</a></li>
                        <li><a href="#about">عن الهيئة</a></li>
                        <li><a href="#management">الإدارية</a></li>
                        <li><a href="#membership">العضوية</a></li>
                        <li><a href="#certification">اعتماد المدربين</a></li>
                        <li><a href="#programs">البرامج التدريبية</a></li>
                        <li><a href="#verify">التحقق من الشهادات</a></li>
                        <li><a href="#contact">اتصل بنا</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- الصفحة الرئيسية -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <h2>الهيئة الدولية للمدربين</h2>
                <p>نعمل على رفع كفاءة المدربين وتطوير مهاراتهم لتحقيق التميز في مجال التدريب</p>
                <div class="quick-links">
                    <a href="#membership" class="btn">انضم كمدرب</a>
                    <a href="#verify" class="btn btn-outline">تحقق من الشهادات</a>
                    <a href="#news" class="btn btn-outline">آخر الأخبار</a>
                </div>
            </div>
        </div>
    </section>

    <!-- عن الهيئة -->
    <section id="about">
        <div class="container">
            <div class="section-title">
                <h2>عن الهيئة</h2>
                <p>هيئة مستقلة تهدف إلى تطوير مهنة التدريب ورفع كفاءة المدربين وفق معايير عالمية</p>
            </div>
            <div class="cards">
                <div class="card">
                    <div class="card-content">
                        <h3>التعريف</h3>
                        <p>الهيئة الدولية للمدربين هي منظمة مهنية دولية تسعى إلى تطوير مهنة التدريب ورفع مستوى المدربين حول العالم من خلال وضع معايير مهنية عالية وتقديم برامج تطويرية متخصصة.</p>
                    </div>
                </div>
                <div class="card">
                    <div class="card-content">
                        <h3>الأهداف والرسالة</h3>
                        <p>رسالتنا هي الارتقاء بمهنة التدريب من خلال تأهيل مدربين متميزين قادرين على إحداث تغيير إيجابي في مجتمعاتهم. نهدف إلى بناء معايير عالمية للتدريب وتطوير آليات اعتماد للمدربين والمؤسسات التدريبية.</p>
                    </div>
                </div>
                <div class="card">
                    <div class="card-content">
                        <h3>النظام الأساسي / اللوائح</h3>
                        <p>تعمل الهيئة وفق نظام أساسي ولوائح تنظيمية تحدد معايير العضوية وآليات اعتماد المدربين ومدونات السلوك المهني، مما يضمن جودة عالية ومهنية في جميع أنشطتها وخدماتها.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- الإدارية -->
    <section id="management" class="bg-light">
        <div class="container">
            <div class="section-title">
                <h2>الهيكل الإداري</h2>
                <p>تعرف على الهيكل التنظيمي والقيادات الإدارية للهيئة</p>
            </div>
            <div class="cards">
                <div class="card">
                    <div class="card-img">
                        <img src="https://via.placeholder.com/400x300" alt="رئيس الهيئة">
                    </div>
                    <div class="card-content">
                        <h3>رئيس الهيئة</h3>
                        <p>د. أحمد السيد</p>
                        <p>خبير في مجال التدريب والتطوير مع أكثر من 20 عاماً من الخبرة.</p>
                    </div>
                </div>
                <div class="card">
                    <div class="card-img">
                        <img src="https://via.placeholder.com/400x300" alt="الهيكل التنظيمي">
                    </div>
                    <div class="card-content">
                        <h3>الهيكل التنظيمي</h3>
                        <p>تعرف على الهيكل التنظيمي للهيئة والإدارات المختلفة التي تضمن سير العمل بشكل منظم وفعال.</p>
                    </div>
                </div>
                <div class="card">
                    <div class="card-img">
                        <img src="https://via.placeholder.com/400x300" alt="لجان الهيئة">
                    </div>
                    <div class="card-content">
                        <h3>لجان الهيئة</h3>
                        <p>لجنة التدريب - لجنة الاعتماد - اللجنة العلمية. كل لجنة تضم مجموعة من الخبراء المتخصصين في مجالها.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- العضوية -->
    <section id="membership">
        <div class="container">
            <div class="section-title">
                <h2>العضوية</h2>
                <p>انضم إلى شبكة المدربين المعتمدين دولياً واستفد من مزايا العضوية</p>
            </div>
            <div class="cards">
                <div class="card">
                    <div class="card-content">
                        <h3>أنواع العضويات</h3>
                        <ul>
                            <li>عضو مبتدئ (للخريجين الجدد)</li>
                            <li>عضو عامل (للمدربين الممارسين)</li>
                            <li>عضو خبير (لذوي الخبرة الطويلة)</li>
                            <li>عضو زميل (للمساهمين البارزين في مجال التدريب)</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-content">
                        <h3>مزايا العضوية</h3>
                        <ul>
                            <li>شهادة عضوية معتمدة</li>
                            <li>الحصول على بطاقة تعريفية</li>
                            <li>الدعم في الحصول على فرص تدريبية</li>
                            <li>الاشتراك في النشرات والدوريات المتخصصة</li>
                            <li>خصومات على البرامج التدريبية</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-content">
                        <h3>نموذج طلب العضوية</h3>
                        <form id="membershipForm">
                            <div class="form-group">
                                <label for="name">الاسم الكامل</label>
                                <input type="text" id="name" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label for="email">البريد الإلكتروني</label>
                                <input type="email" id="email" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label for="phone">رقم الهاتف</label>
                                <input type="tel" id="phone" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label for="type">نوع العضوية المطلوبة</label>
                                <select id="type" class="form-control" required>
                                    <option value="">اختر نوع العضوية</option>
                                    <option value="beginner">عضو مبتدئ</option>
                                    <option value="active">عضو عامل</option>
                                    <option value="expert">عضو خبير</option>
                                    <option value="fellow">عضو زميل</option>
                                </select>
                            </div>
                            <button type="submit" class="btn">تقديم الطلب</button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- اعتماد المدربين -->
    <section id="certification" class="bg-light">
        <div class="container">
            <div class="section-title">
                <h2>اعتماد المدربين</h2>
                <p>احصل على اعتمادك كمدرب معتمد دولياً من الهيئة الدولية للمدربين</p>
            </div>
            <div class="cards">
                <div class="card">
                    <div class="card-content">
                        <h3>شروط اعتماد المدرب</h3>
                        <ul>
                            <li>الحصول على درجة البكالوريوس كحد أدنى</li>
                            <li>خبرة لا تقل عن 3 سنوات في مجال التخصص</li>
                            <li>اجتياز البرنامج التأهيلي للهيئة</li>
                            <li>التقيد بمدونة الأخلاقيات المهنية</li>
                            <li>تقديم محفظة أعمال سابقة</li>
                        </ul>
                    </div>
                </div>
                <div class="card">
                    <div class="card-content">
                        <h3>مراحل التقييم</h3>
                        <ol>
                            <li>تقديم الطلب والوثائق المطلوبة</li>
                            <li>التقييم الأولي للوثائق</li>
                            <li>اجتياز المقابلة الشخصية</li>
                            <li>عرض تدريبي تجريبي</li>
                            <li>إصدار القرار النهائي</li>
                        </ol>
                    </div>
                </div>
                <div class="card">
                    <div class="card-content">
                        <h3>نموذج طلب الاعتماد</h3>
                        <form id="certificationForm">
                            <div class="form-group">
                                <label for="fullname">الاسم الكامل</label>
                                <input type="text" id="fullname" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label for="cv">رفع السيرة الذاتية</label>
                                <input type="file" id="cv" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label for="certificates">رفع الشهادات</label>
                                <input type="file" id="certificates" class="form-control" multiple required>
                            </div>
                            <div class="form-group">
                                <label for="experience">سنوات الخبرة</label>
                                <input type="number" id="experience" class="form-control" min="0" required>
                            </div>
                            <button type="submit" class="btn">تقديم الطلب</button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- البرامج التدريبية -->
    <section id="programs">
        <div class="container">
            <div class="section-title">
                <h2>البرامج التدريبية</h2>
                <p>برامجنا التدريبية المصممة لتطوير مهارات المدربين وفق أحدث المعايير العالمية</p>
            </div>
            <div class="cards">
                <div class="card">
                    <div class="card-img">
                        <img src="https://via.placeholder.com/400x300" alt="الدورات وورش العمل">
                    </div>
                    <div class="card-content">
                        <h3>الدورات وورش العمل</h3>
                        <p>نقدم مجموعة متنوعة من الدورات وورش العمل التي تغطي مختلف الجوانب التدريبية من التخطيط إلى التنفيذ والتقييم.</p>
                        <a href="#" class="btn">استعراض الدورات</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-img">
                        <img src="https://via.placeholder.com/400x300" alt="الشهادات المهنية">
                    </div>
                    <div class="card-content">
                        <h3>الشهادات المهنية</h3>
                        <p>برامج شهادات مهنية متخصصة في مختلف مجالات التدريب، مصممة لتطوير المهارات ورفع الكفاءة المهنية.</p>
                        <a href="#" class="btn">استعراض الشهادات</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-img">
                        <img src="https://via.placeholder.com/400x300" alt="مواعيد البرامج">
                    </div>
                    <div class="card-content">
                        <h3>مواعيد البرامج</h3>
                        <p>تقويم شامل بمواعيد جميع البرامج التدريبية القادمة ومواعيد التسجيل فيها وأماكن انعقادها.</p>
                        <a href="#" class="btn">عرض التقويم</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- التحقق من الشهادات -->
    <section id="verify" class="bg-light">
        <div class="container">
            <div class="section-title">
                <h2>التحقق من الشهادات</h2>
                <p>يمكنك التحقق من صحة الشهادات الصادرة عن الهيئة الدولية للمدربين</p>
            </div>
            <div class="cards">
                <div class="card">
                    <div class="card-content">
                        <h3>التحقق من الشهادات</h3>
                        <form id="verifyForm">
                            <div class="form-group">
                                <label for="certificateNumber">رقم الشهادة</label>
                                <input type="text" id="certificateNumber" class="form-control" placeholder="أدخل رقم الشهادة" required>
                            </div>
                            <button type="submit" class="btn">تحقق</button>
                        </form>
                        <div id="verificationResult" style="display: none; margin-top: 20px; padding: 15px; border-radius: 5px;"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- الأخبار والفعاليات -->
    <section id="news">
        <div class="container">
            <div class="section-title">
                <h2>الأخبار والفعاليات</h2>
                <p>تابع آخر أخبار الهيئة وفعالياتها القادمة</p>
            </div>
            <div class="cards">
                <div class="card">
                    <div class="card-img">
                        <img src="https://via.placeholder.com/400x300" alt="مؤتمر المدربين الدولي">
                    </div>
                    <div class="card-content">
                        <h3>مؤتمر المدربين الدولي</h3>
                        <p>ينعقد المؤتمر السنوي للمدربين الدوليين في شهر ديسمبر القادم بمشاركة خبراء من around the world.</p>
                        <a href="#" class="btn">قراءة المزيد</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-img">
                        <img src="https://via.placeholder.com/400x300" alt="ورشة عمل التخطيط الاستراتيجي">
                    </div>
                    <div class="card-content">
                        <h3>ورشة عمل التخطيط الاستراتيجي</h3>
                        <p>ورشة عمل متخصصة في التخطيط الاستراتيجي للتدريب، تنعقد الأسبوع القادم لمدة 3 أيام.</p>
                        <a href="#" class="btn">قراءة المزيد</a>
                    </div>
                </div>
                <div class="card">
                    <div class="card-img">
                        <img src="https://via.placeholder.com/400x300" alt="إعلانات الهيئة">
                    </div>
                    <div class="card-content">
                        <h3>إعلانات الهيئة</h3>
                        <p>تابع آخر إعلانات الهيئة من فرص تدريبية ووظيفية ودعوات للمشاركة في الفعاليات القادمة.</p>
                        <a href="#" class="btn">قراءة المزيد</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- اتصل بنا -->
    <section id="contact" class="bg-light">
        <div class="container">
            <div class="section-title">
                <h2>اتصل بنا</h2>
                <p>يسعدنا تواصلكم معنا لأي استفسارات أو مقترحات</p>
            </div>
            <div class="cards">
                <div class="card">
                    <div class="card-content">
                        <h3>معلومات التواصل</h3>
                        <ul>
                            <li>البريد الإلكتروني: info@trainers.org</li>
                            <li>الهاتف: 00966123456789</li>
                            <li>الواتساب: 00966123456789</li>
                            <li>العنوان: الرياض، المملكة العربية السعودية</li>
                        </ul>
                        <div class="social-links">
                            <a href="#"><i class="fab fa-twitter">T</i></a>
                            <a href="#"><i class="fab fa-facebook-f">F</i></a>
                            <a href="#"><i class="fab fa-instagram">I</i></a>
                            <a href="#"><i class="fab fa-linkedin-in">L</i></a>
                        </div>
                    </div>
                </div>
                <div class="card">
                    <div class="card-content">
                        <h3>نموذج التواصل</h3>
                        <form id="contactForm">
                            <div class="form-group">
                                <label for="contactName">الاسم</label>
                                <input type="text" id="contactName" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label for="contactEmail">البريد الإلكتروني</label>
                                <input type="email" id="contactEmail" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label for="contactSubject">الموضوع</label>
                                <input type="text" id="contactSubject" class="form-control" required>
                            </div>
                            <div class="form-group">
                                <label for="contactMessage">الرسالة</label>
                                <textarea id="contactMessage" class="form-control" required></textarea>
                            </div>
                            <button type="submit" class="btn">إرسال</button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- الفوتر -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>عن الهيئة</h3>
                    <p>الهيئة الدولية للمدربين هي منظمة مهنية دولية تسعى إلى تطوير مهنة التدريب ورفع مستوى المدربين حول العالم.</p>
                </div>
                <div class="footer-column">
                    <h3>روابط سريعة</h3>
                    <ul>
                        <li><a href="#home">الرئيسية</a></li>
                        <li><a href="#about">عن الهيئة</a></li>
                        <li><a href="#membership">العضوية</a></li>
                        <li><a href="#certification">اعتماد المدربين</a></li>
                        <li><a href="#contact">اتصل بنا</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>وسائل التواصل</h3>
                    <ul>
                        <li>البريد: info@trainers.org</li>
                        <li>الهاتف: 00966123456789</li>
                        <li>الواتساب: 00966123456789</li>
                    </ul>
                    <div class="social-links">
                        <a href="#"><i>T</i></a>
                        <a href="#"><i>F</i></a>
                        <a href="#"><i>I</i></a>
                        <a href="#"><i>L</i></a>
                    </div>
                </div>
            </div>
            <div class="copyright">
                <p>جميع الحقوق محفوظة &copy; الهيئة الدولية للمدربين 2023</p>
            </div>
        </div>
    </footer>

    <script>
        // القائمة المتحركة
        document.querySelector('.mobile-menu-btn').addEventListener('click', function() {
            document.getElementById('menu').classList.toggle('show');
        });

        // التحقق من الشهادات
        document.getElementById('verifyForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const certificateNumber = document.getElementById('certificateNumber').value;
            const resultDiv = document.getElementById('verificationResult');
            
            // محاكاة للتحقق من الشهادة (في الواقع سيتم الاتصال بقاعدة البيانات)
            const validCertificates = ['ITC12345', 'ITC67890', 'ITC54321'];
            
            if (validCertificates.includes(certificateNumber)) {
                resultDiv.style.display = 'block';
                resultDiv.style.backgroundColor = '#d4edda';
                resultDiv.style.color = '#155724';
                resultDiv.innerHTML = '<strong>صحيحة:</strong> هذه الشهادة صادرة عن الهيئة الدولية للمدربين ومسجلة في سجلاتنا.';
            } else {
                resultDiv.style.display = 'block';
                resultDiv.style.backgroundColor = '#f8d7da';
                resultDiv.style.color = '#721c24';
                resultDiv.innerHTML = '<strong>غير صحيحة:</strong> رقم الشهادة غير مسجل في سجلاتنا. يرجى التأكد من الرقم والمحاولة مرة أخرى.';
            }
        });

        // إرسال النماذج
        const forms = document.querySelectorAll('form');
        forms.forEach(form => {
            form.addEventListener('submit', function(e) {
                e.preventDefault();
                alert('تم إرسال البيانات بنجاح! سيتم التواصل معك قريباً.');
                form.reset();
            });
        });

        // التمرير السلس للروابط
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
