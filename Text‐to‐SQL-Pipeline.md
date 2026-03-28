# API ve Yapay Zeka Entegrasyonu (Text-to-SQL Pipeline)

Bu sayfa, sistemin doğal dil sorgularını nasıl işlediğini, yapay zeka entegrasyonunun nasıl kurulduğunu ve sorgu pipeline’ının teknik detaylarını açıklar.

---

## 1. Genel Çalışma Mantığı

Sistem, kullanıcının yazdığı doğal dildeki soruyu alarak bunu PostgreSQL uyumlu bir SQL sorgusuna dönüştürür ve sonucu kullanıcıya sunar.

Genel akış:

- Kullanıcı doğal dilde soru girer  
- Backend API isteği alır  
- Soru LLM (Llama 3) modeline gönderilir  
- Model SQL sorgusu üretir  
- SQL güvenlik kontrolünden geçirilir  
- Veritabanında çalıştırılır  
- Sonuç JSON formatında döndürülür  

---

## 2. API Katmanı

Sistem REST mimarisi ile çalışır.

### Ana endpoint

`POST /api/query`

Bu endpoint, kullanıcıdan gelen doğal dil sorusunu alır ve servis katmanına iletir.

### Controller yapısı

```java
@PostMapping("/query")
public QueryResponse query(@RequestBody(required = false) QueryRequest request) {
    String question = request == null ? null : request.getQuestion();
    return queryService.query(question);
}
```

### Test endpoint

`GET /api/test`

Bu endpoint sistemin çalıştığını kontrol etmek için kullanılır.

---

## 3. LLM (Yapay Zeka) Entegrasyonu

Doğal dil → SQL dönüşümü için Llama 3 modeli kullanılmaktadır.

### Yapı

- Model: Llama 3  
- Çalışma şekli: Lokal (Ollama)  
- İletişim: HTTP API  

### Örnek istek yapısı

```java
Map<String, Object> requestBody = Map.of(
    "model", ollamaModel,
    "prompt", prompt,
    "stream", false
);
```

Bu yaklaşım sayesinde:

- Harici API bağımlılığı yoktur  
- Veri gizliliği korunur  
- Sistem offline çalışabilir  

---

## 4. Prompt Yapısı

Modelin doğru SQL üretmesi için özel bir prompt sistemi oluşturulmuştur.

Prompt içinde:

- SQL üretim kuralları  
- İzin verilen tablolar  
- Güvenlik kısıtları  
- Örnek sorgular (few-shot)  

### Örnek kurallar

- Sadece SELECT sorguları üret  
- Açıklama yazma  
- Markdown kullanma  
- Sadece classes, students, grades tablolarını kullan  
- Gerekirse LIMIT ekle  

---

## 5. Şema Bilgisinin Kullanımı

Modelin doğru SQL yazabilmesi için veritabanı şeması prompt içerisine eklenir.

İlişkiler:

```
classes.id = students.class_id
students.id = grades.student_id
```

Bu sayede model:

- Doğru JOIN kurabilir  
- Doğru kolonları seçebilir  

---

## 6. SQL Post-Processing

Model çıktısı doğrudan çalıştırılmadan önce temizlenir.

### Yapılan işlemler

- Markdown blokları kaldırılır  
- SQL dışı metinler temizlenir  
- İlk SELECT ifadesi alınır  
- Gereksiz `;` karakteri kaldırılır  

---

## 7. QueryService (Execution Katmanı)

Bu katman sistemin ana iş mantığını içerir.

### Görevleri

- LLM’den SQL almak  
- SQL’i güvenli hale getirmek  
- Veritabanında çalıştırmak  
- Sonucu formatlamak  

---

### 7.1 Güvenlik (Sanitization)

Sistemde sadece güvenli sorgulara izin verilir.

Kontroller:

- Sadece SELECT sorguları  
- INSERT, DELETE, DROP vb. yasak  
- Sadece izin verilen tablolar  
- Maksimum sorgu uzunluğu kontrolü  
- LIMIT zorunluluğu  

```java
if (!lower.startsWith("select")) {
    throw new IllegalArgumentException("Sadece SELECT sorguları desteklenir.");
}
```

---

### 7.2 Sonuç Formatı

API cevabı aşağıdaki bilgileri içerir:

- columns → kolon isimleri  
- rows → veri satırları  
- status → success / error  
- debug → teknik bilgiler  

---

## 8. Sistem Durumu

Mevcut durumda sistem:

- Doğal dil → SQL dönüşümünü gerçekleştirebilmektedir  
- JOIN içeren sorguları çalıştırabilmektedir  
- Gerçek veritabanı ile entegre çalışmaktadır  

---

## Sonuç

Bu katman ile birlikte sistem:

- Statik bir backend uygulamasından  
- Yapay zeka destekli dinamik bir sorgu motoruna  

dönüşmüştür.