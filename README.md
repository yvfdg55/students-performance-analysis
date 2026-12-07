# تحليل أداء الطلاب في إحدى المدارس

تحليل استكشافي لبيانات أداء 1000 طالب/طالبة في مواد **الرياضيات والقراءة والكتابة** باستخدام Python وJupyter Notebook.

## محتويات المشروع

- `StudentsPerformance.csv`: مجموعة البيانات المستخدمة في التحليل.
- `students_performance.ipynb`: دفتر Jupyter يتضمن تنظيف البيانات، الإحصاءات الوصفية، الرسوم البيانية، وتحليل عوامل مرتبطة بالنتائج.

## أهداف التحليل

يتناول الدفتر الموضوعات الآتية:

- فحص بنية البيانات والقيم المفقودة والتكرارات والقيم الفريدة.
- إعادة تسمية بعض الأعمدة لتسهيل استخدامها برمجيًا.
- حساب الإحصاءات الوصفية ومتوسطات درجات المواد الثلاث.
- قياس عدد الطلاب الحاصلين على الدرجة الكاملة.
- تصنيف النجاح في كل مادة وفق حد نجاح قدره 50 درجة.
- مقارنة النتائج حسب الجنس ومستوى تعليم الوالدين.
- استكشاف أثر الغداء ودورة الإعداد للاختبار وبعض الخصائص الديموغرافية.
- عرض توزيعات الدرجات باستخدام مخططات التوزيع والصندوق والرسوم الدائرية.

## المتطلبات

- Python 3.9 أو أحدث
- Jupyter Notebook أو JupyterLab
- pandas
- matplotlib
- seaborn

يمكن تثبيت الحزم بالأمر التالي:

```bash
pip install pandas matplotlib seaborn jupyter
```

## التشغيل

1. افتح مجلد المشروع في Jupyter أو JupyterLab.
2. شغّل الملف `students_performance.ipynb`.
3. نفّذ الخلايا بالترتيب من البداية إلى النهاية.

> يجب أن يبقى ملف `StudentsPerformance.csv` في المجلد نفسه الموجود فيه دفتر Jupyter.

## English Summary

An exploratory data analysis of student performance in **math, reading, and writing** using Python and Jupyter Notebook.

The notebook covers data inspection, missing-value and duplicate checks, descriptive statistics, full-mark counts, pass/fail classification with a threshold of 50, score distributions, and comparisons by gender, parental education, lunch type, test preparation, and other demographic attributes.

### Files

- `StudentsPerformance.csv` — the dataset used for the analysis.
- `students_performance.ipynb` — the complete Jupyter analysis notebook.

### Run locally

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook students_performance.ipynb
```

Make sure `StudentsPerformance.csv` remains in the same directory as the notebook.
