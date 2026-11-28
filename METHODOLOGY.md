# 🔬 Методология аудита безопасности ИТД (com.itd.app)

> **Версия документа:** 1.0  
> **Дата:** 28 ноября 2026 г.  
> **Аудитор:** demon64k  
> **Репозиторий:** [Analiz-bezopasnosti-ITD-v1.0.13](https://github.com/demon64k/Analiz-bezopasnosti-ITD-v1.0.13)

---

## 📋 Обзор методологии

Данный отчёт составлен на основе комплексного подхода, сочетающего **статический анализ**, **анализ документации**, **сетевой аудит** и **количественную оценку рисков**. Все этапы воспроизводимы при наличии тех же инструментов и версии APK.

---

## 🛠️ Используемые инструменты

### 1. Статический анализ APK

| Инструмент | Версия | Назначение | Ссылка |
|------------|--------|------------|--------|
| **JADX** | 1.4.7 | Декомпиляция APK → Java/Kotlin код | [GitHub](https://github.com/skylot/jadx) |
| **APKTool** | 2.9.3 | Декомпиляция ресурсов и AndroidManifest.xml | [GitHub](https://github.com/iBotPeaches/Apktool) |
| **MobSF** | 3.9.2 | Автоматизированный статический анализ + отчёт | [GitHub](https://github.com/MobSF/Mobile-Security-Framework-MobSF) |
| **Androguard** | 4.0.0 | Анализ структуры APK, поиск сигнатур SDK | [GitHub](https://github.com/androguard/androguard) |

### 2. Анализ трекеров и SDK

| Инструмент | Назначение | Ссылка |
|------------|------------|--------|
| **Exodus Privacy** | Автоматическое обнаружение трекеров в APK | [exodus-privacy.eu.org](https://reports.exodus-privacy.eu.org) |
| **AppBrain SDK Detector** | Определение рекламных SDK | [appbrain.com](https://www.appbrain.com) |
| **ETIP** | База данных трекеров и их поведения | [etip.exodus-privacy.eu.org](https://etip.exodus-privacy.eu.org) |

### 3. Сетевой анализ

| Инструмент | Назначение | Ссылка |
|------------|------------|--------|
| **Wireshark** | Анализ сетевого трафика (опционально) | [wireshark.org](https://www.wireshark.org) |
| **mitmproxy** | Перехват HTTPS-трафика (требует root/cert pinning bypass) | [mitmproxy.org](https://mitmproxy.org) |
| **dnslookup** | Определение провайдера инфраструктуры | Встроенный |
| **SSL Labs** | Анализ TLS-конфигурации сервера | [ssllabs.com](https://www.ssllabs.com/ssltest/) |

### 4. Анализ документации и политик

- **Google Play Data Safety Section** — официальный раздел безопасности приложения
- **Политика конфиденциальности:** `https://xn--d1ah4a.com/privacy`
- **Пользовательское соглашение:** `https://xn--d1ah4a.com/terms`
- **Google Play Developer Program Policies** (раздел 4.3: Misrepresentation)

### 5. Количественная оценка рисков

- **CVSS v3.1** (Common Vulnerability Scoring System) — стандартная методика оценки уязвимостей
- **OWASP Mobile Top 10** — бенчмаркинг по отраслевым стандартам
- **Матрица рисков** (вероятность × влияние)

---

## 📊 Этапы аудита

### Этап 1: Сбор информации
1. Загрузка APK из Google Play (через APKMirror или аналогичные сервисы)
2. Фиксация метаданных: версия, дата сборки, размер, хэши (MD5, SHA-256)
3. Сбор публичной информации о разработчике из Google Play

### Этап 2: Статический анализ
1. Декомпиляция APK через **JADX** для анализа Java/Kotlin кода
2. Извлечение `AndroidManifest.xml` через **APKTool** для анализа разрешений
3. Поиск сигнатур известных SDK (ironSource, Sentry, Firebase и др.)
4. Анализ сетевых endpoint'ов в коде приложения

### Этап 3: Анализ трекеров
1. Загрузка APK на **Exodus Privacy** для автоматического обнаружения трекеров
2. Перекрёстная проверка через **AppBrain SDK Detector**
3. Изучение поведения каждого трекера через **ETIP**

### Этап 4: Анализ документации
1. Сравнение заявления в Data Safety с реальным поведением приложения
2. Анализ политики конфиденциальности на полноту и соответствие
3. Проверка соответствия Google Play Developer Program Policies

### Этап 5: Сетевой анализ
1. DNS lookup для определения инфраструктуры (Cloudflare)
2. Анализ SSL/TLS сертификатов
3. (Опционально) Перехват трафика через mitmproxy для подтверждения передачи данных

### Этап 6: Оценка рисков
1. Присвоение CVSS v3.1 score на основе выявленных уязвимостей
2. Построение матрицы рисков
3. Разработка сценариев угроз

### Этап 7: Формирование отчёта
1. Структурирование находок по категориям
2. Разработка рекомендаций по минимизации рисков
3. Подготовка инструкции по подаче жалобы в Google Play

---

## 🔄 Воспроизводимость

Для воспроизведения аудита необходимы:

1. **APK-файл** версии 1.0.13 (com.itd.app)
2. **Инструменты:** JADX, APKTool, MobSF
3. **Доступ к Exodus Privacy** (бесплатно)
4. **Базовые знания** Android-разработки и безопасности

### Команды для воспроизведения:

```bash
# Декомпиляция через APKTool
apktool d itd.apk -o itd_decompiled

# Декомпиляция через JADX
jadx itd.apk -d jadx_output

# Запуск MobSF (Docker)
docker run -it -p 8000:8000 opensecurity/mobile-security-framework-mobsf

# Анализ через Androguard (Python)
python3 -c "from androguard.misc import AnalyzeAPK; a,d,x = AnalyzeAPK('itd.apk'); print(a.get_permissions())"
