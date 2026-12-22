# API Spec Summary and Function Scripts for JMeter 5\.6\.3

ผมจะตรวจสอบเอกสารของ JMeter 5.6.3 ก่อน เพื่อให้ function, สคริปต์ และคำสั่งตรงกับเวอร์ชันนี้จริง

# สรุป API Spec และ Function Scripts สำหรับ Simulate ด้วย JMeter 5.6.3

---

## 0. Baseline ของ JMeter 5.6.3

- JMeter 5.6.x ต้องใช้ Java 8 ขึ้นไป และแนะนำ Java 17 ขึ้นไป
- Groovy ที่มากับ 5.6.3 คือ 3.0.20 รวม groovy-json และ groovy-jsr223 ใช้ `groovy.json.JsonOutput` ได้เลยโดยไม่ต้องเพิ่ม library ให้เขียนเป็น Groovy 3 syntax เท่านั้น
- Java 15 ขึ้นไปไม่มี Nashorn แล้ว จึงไม่ควรใช้ `__javaScript` ให้ใช้ `__groovy` แทน
- format ของวันที่ใน `__time` ใช้ DateTimeFormatter ตั้งแต่ JMeter 5.5 ซึ่งต่างจาก SimpleDateFormat เล็กน้อย เช่น ตัว `u` ตอนนี้หมายถึงปี
- ตรวจเวอร์ชันด้วย `jmeter -v` และทดสอบ function ที่ เมนู Tools → Function Helper Dialog

---

## 1. Template สรุป API Spec ที่ต้องมีก่อนเขียน Test

| หมวด | รายละเอียดที่ต้องเก็บ |
| --- | --- |
| **Endpoint** | Method, Protocol, Host, Port, Path, Path/Query params |
| **Headers** | Content-Type, Authorization, X-Request-ID, X-Correlation-ID, API Key |
| **Auth** | Bearer / OAuth2 / Basic / HMAC Signature, อายุ Token |
| **Request Body** | รูปแบบ (JSON/XML/Form/Multipart/GraphQL), ชื่อ field, type, required, constraint (min/max/regex/enum) |
| **Response** | Status code ที่คาดหวัง, field ที่ต้อง extract (token, id), Assertion |
| **Non-functional** | Rate limit, SLA (p95/p99), Target TPS, ขนาด payload, Idempotency key |

### Mapping ชนิดข้อมูลใน Spec → Function (built-in เท่านั้น)

| ชนิดใน Spec | ใช้อะไร |
| --- | --- |
| string (enum) | `${__groovy('A B C'.tokenize()[java.util.concurrent.ThreadLocalRandom.current().nextInt(3)])}` |
| string (อิสระ) | `${__RandomString(8,abcdefghijklmnopqrstuvwxyz)}` |
| integer (min–max) | `${__Random(1,100)}` |
| decimal | `${__groovy(Math.round(Math.random()*999900)/100.0)}` |
| boolean | `${__groovy(java.util.concurrent.ThreadLocalRandom.current().nextBoolean())}` |
| UUID | `${__UUID()}` |
| date / datetime | `__RandomDate`, `__time`, `__timeShift` |
| running no. | `${__counter(FALSE,seq)}` + `${__threadNum}` |
| array / nested | JSR223 PreProcessor (Groovy) |
| file / binary | JSR223 + Files Upload |
| signature / checksum | JSR223 (HMAC, check digit) |

ตัวอย่าง enum ข้างบนใช้ `tokenize()` เพราะไม่มีเครื่องหมายคอมมาให้ต้อง escape ถ้าอยากได้ `__chooseRandom` จริงๆ ให้ติดตั้ง Custom JMeter Functions ผ่าน Plugins Manager

---

## 2. Function Cheat Sheet (built-in ใน 5.6.3)

| Function | ตัวอย่าง | ผลลัพธ์ |
| --- | --- | --- |
| `__UUID` | `${__UUID()}` | `c69e0dd1-ac6b-...` |
| `__Random` | `${__Random(1000,9999,myId)}` | `5821` |
| `__RandomString` | `${__RandomString(6,ABCDEF0123)}` | `A3F0C1` |
| `__RandomFromMultipleVars` | `${__RandomFromMultipleVars(s1\|s2\|s3)}` | สุ่มจากค่าของตัวแปร s1, s2, s3 |
| `__time` (ms) | `${__time()}` | epoch ms |
| `__time` (sec) | `${__time(/1000,)}` | epoch sec |
| `__time` (format) | `${__time(yyyy-MM-dd'T'HH:mm:ss,)}` | `2026-11-26T10:30:00` |
| `__timeShift` | `${__timeShift(yyyy-MM-dd,,P7D,,)}` | วันนี้ + 7 วัน |
| `__RandomDate` | `${__RandomDate(yyyy-MM-dd,1970-01-01,2005-12-31,,)}` | วันที่สุ่มในช่วง |
| `__counter` | `${__counter(FALSE,seq)}` | 1, 2, 3... |
| `__threadNum` | `${__threadNum}` | เลข Thread (เริ่มที่ 1) |
| `__P` | `${__P(env,uat)}` | อ่านจาก `-Jenv=...` |
| `__digest` | `${__digest(SHA-256,text,,,hash)}` | hash (ไม่ใช่ HMAC) |
| `__urlencode` | `${__urlencode(a b&c)}` | `a+b%26c` |
| `__escapeXml` | `${__escapeXml(${note})}` | escape `<`, `&` สำหรับ XML |
| `__groovy` | `${__groovy(UUID.randomUUID().toString())}` | รัน Groovy |

### ข้อควรระวัง (ตรวจกับเอกสาร 5.6.3 แล้ว)

- **Comma:** ถ้าพารามิเตอร์มีเครื่องหมายคอมมา ต้อง escape เป็น `\,` ไม่เช่นนั้น JMeter จะตีความเป็นตัวแบ่งพารามิเตอร์ เช่น `${__groovy(String.format('%.2f'\, 12.3456))}`
- `__groovy`** กับตัวแปร:** ควรอ่านค่าผ่าน `vars.get("x")` แทนการแทน `"${x}"` ลงในสคริปต์ เพราะสคริปต์ที่เปลี่ยนทุกครั้งจะ cache ไม่ได้
- `__counter`**:** เรียกหลายครั้งใน iteration เดียวกันจะไม่เพิ่มค่าต่อ และ global counter (`FALSE`) แยกกันตามแต่ละจุดที่เรียก ให้เรียกครั้งเดียวพร้อมตั้งชื่อตัวแปร แล้วอ้าง `${seq}` ที่อื่น
- `__P`**:** ถ้าไม่ระบุค่า default จะได้ `1` ควรใส่ default ทุกครั้ง
- `__RandomDate`**:** ต้องระบุวันที่สิ้นสุดเสมอ ส่วนวันที่เริ่มต้นถ้าไม่ใส่จะเป็นวันนี้ เขียนวันที่ทั้งสองให้ตรงกับ pattern ใน format เช่น format `dd MM yyyy` ก็ต้องเป็น `08 07 2050`
- `__timeShift`**:** ลำดับพารามิเตอร์คือ format, วันที่ที่จะเลื่อน, ช่วงเวลา, locale, ชื่อตัวแปร ช่วงเวลาใช้ java.time.Duration เช่น `P7D`, `PT2H`, `-P30D` ใช้เดือนหรือปี (`P1M`) ไม่ได้ ถ้าต้องการให้ใช้ Groovy `java.time.LocalDate.now().minusMonths(1).toString()`
- **Test Plan level:** ค่าใน User Defined Variables ถูกแทนครั้งเดียวตอนเริ่มเทสต์ ถ้าต้องการค่าสุ่มต่อ request ให้ใส่ function ใน Sampler โดยตรง

---

## 3. ตัวอย่างแยกตามรูปแบบ Request

### 3.1 Path + Query Parameters

**Path:** `/api/v1/users/${__Random(1000,9999)}/orders`

| Parameter | Value |
| --- | --- |
| `status` | `${__groovy('NEW PAID SHIPPED'.tokenize()[java.util.concurrent.ThreadLocalRandom.current().nextInt(3)])}` |
| `page` | `${__Random(1,10)}` |
| `from` | `${__timeShift(yyyy-MM-dd,,-P30D,,)}` |

### 3.2 Headers (HTTP Header Manager)

```
Content-Type:     application/json
X-Request-ID:     ${__UUID()}
X-Timestamp:      ${__time()}
X-Correlation-ID: ${__threadNum}-${__UUID()}
Authorization:    Bearer ${accessToken}
```

### 3.3 JSON Body (Body Data)

```
{
  "requestId": "${__UUID()}",
  "customer": {
    "id": "CUST${__RandomString(8,0123456789)}",
    "name": "User_${__RandomString(6,abcdefghijklmnopqrstuvwxyz)}",
    "email": "${__RandomString(8,abcdefghijklmnopqrstuvwxyz0123456789)}@test.example.com",
    "phone": "08${__Random(10000000,99999999)}",
    "birthDate": "${__RandomDate(yyyy-MM-dd,1970-01-01,2005-12-31,,)}"
  },
  "amount": ${__groovy(Math.round(Math.random()*999900)/100.0)},
  "vip": ${__groovy(java.util.concurrent.ThreadLocalRandom.current().nextBoolean())},
  "createdAt": "${__time(yyyy-MM-dd'T'HH:mm:ss,)}"
}
```

field ที่เป็นตัวเลขและ boolean ต้องไม่มี `"` ครอบ

### 3.4 Form URL-Encoded

ใส่ใน HTTP Request → Parameters (ติ๊ก **Encode?**)

| Name | Value |
| --- | --- |
| `username` | `user${__counter(FALSE,userSeq)}` |
| `password` | `${__RandomString(12,abcXYZ0123!@#)}` |
| `ref` | `${__UUID()}` |

### 3.5 Multipart/form-data (Upload ไฟล์)

**JSR223 PreProcessor** (Language: `groovy`) สร้างไฟล์สุ่ม:

```ruby
def f = File.createTempFile('upload_', '.bin')
def bytes = new byte[1024 * 50]            // 50 KB
new Random().nextBytes(bytes)
f.bytes = bytes
vars.put('uploadPath', f.absolutePath)
```

**JSR223 PostProcessor** ลบไฟล์หลังยิงเสร็จ (ไม่ให้ไฟล์สะสมตลอดการรัน):

```ruby
def p = vars.get('uploadPath')
if (p) { new File(p).delete() }
```

ตั้งค่า HTTP Request:

- ติ๊ก **Use multipart/form-data**
- แท็บ **Files Upload**: File Path `${uploadPath}`, Parameter Name `file`, MIME `application/octet-stream`
- Parameters: `description` = `${__RandomString(20,abcdefg)}`

### 3.6 XML / SOAP

Header: `Content-Type: text/xml; charset=UTF-8` และ `SOAPAction: "CreateOrder"`

```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:ns="http://example.com/order">
  <soapenv:Header/>
  <soapenv:Body>
    <ns:CreateOrder>
      <ns:OrderId>${__UUID()}</ns:OrderId>
      <ns:CustomerId>${__Random(10000,99999)}</ns:CustomerId>
      <ns:OrderDate>${__time(yyyy-MM-dd'T'HH:mm:ss,)}</ns:OrderDate>
      <ns:Qty>${__Random(1,20)}</ns:Qty>
      <ns:Note>${__escapeXml(${note})}</ns:Note>
    </ns:CreateOrder>
  </soapenv:Body>
</soapenv:Envelope>
```

ค่าตัวเลข/UUID ไม่ต้อง escape ใช้ `__escapeXml` เฉพาะข้อความอิสระที่อาจมี `<` หรือ `&`

### 3.7 GraphQL

```
{
  "query": "mutation($in: CreateUserInput!){ createUser(input:$in){ id } }",
  "variables": {
    "in": {
      "name": "${__RandomString(6,abcdefghij)}",
      "age": ${__Random(18,60)}
    }
  }
}
```

### 3.8 Array / Nested จำนวนไม่คงที่ (JSR223 PreProcessor)

```
import groovy.json.JsonOutput
import java.util.concurrent.ThreadLocalRandom

def rnd  = ThreadLocalRandom.current()
def skus = ['SKU-A01', 'SKU-B02', 'SKU-C03']

def items = (1..rnd.nextInt(1, 6)).collect {
    [
        sku  : skus[rnd.nextInt(skus.size())],
        qty  : rnd.nextInt(1, 10),
        price: rnd.nextInt(100, 99999) / 100.0
    ]
}

def payload = [
    orderId  : UUID.randomUUID().toString(),
    createdAt: java.time.OffsetDateTime.now().toString(),
    items    : items,
    note     : rnd.nextBoolean() ? 'gift' : null
]

vars.put('orderPayload', JsonOutput.toJson(payload))
```

ใส่ **Body Data** เป็น `${orderPayload}` และตั้ง Content encoding เป็น `UTF-8`

---

## 4. Scripts ขั้นสูง

### 4.1 เลขบัตรประชาชนไทย (Check digit ถูกต้อง)

```ruby
def rnd = java.util.concurrent.ThreadLocalRandom.current()
def d = (0..11).collect { it == 0 ? rnd.nextInt(1, 9) : rnd.nextInt(0, 10) }
int sum = 0
d.eachWithIndex { v, i -> sum += v * (13 - i) }
d << ((11 - (sum % 11)) % 10)
vars.put('thaiNationalId', d.join(''))
```

### 4.2 HMAC-SHA256 Signature

`__digest` ไม่ใช่ HMAC ถ้า API ต้องการ signature ให้ใช้ JSR223 PreProcessor ที่วางต่อจากตัวสร้าง body:

```
import javax.crypto.Mac
import javax.crypto.spec.SecretKeySpec

def secret = props.getProperty('api.secret', 'change-me')   // ส่งด้วย -Japi.secret=xxxx
def ts     = String.valueOf(System.currentTimeMillis())
def body   = vars.get('orderPayload')

def mac = Mac.getInstance('HmacSHA256')
mac.init(new SecretKeySpec(secret.getBytes('UTF-8'), 'HmacSHA256'))
def sig = mac.doFinal((ts + '.' + body).getBytes('UTF-8')).encodeHex().toString()

vars.put('ts', ts)
vars.put('signature', sig)
```

Header: `X-Timestamp: ${ts}` และ `X-Signature: ${signature}`

### 4.3 Correlation (ใช้ค่าจาก Response)

1. **JSON Extractor** หลัง Login: Name `accessToken`, Path `$.data.access_token`, Match No. `1`, Default `TOKEN_NOT_FOUND`
2. ใช้ใน Header: `Authorization: Bearer ${accessToken}`
3. ถ้าต้องการให้ทุก Thread ใช้ token เดียวกัน ให้ Login ใน **setUp Thread Group** แล้วใส่ JSR223 PostProcessor: 

```
props.put('token', vars.get('accessToken'))
```

    Header: `Authorization: Bearer ${__P(token,TOKEN_NOT_FOUND)}`

### 4.4 ค่าที่ต้อง Unique

```
ORD${__time(yyyyMMddHHmmssSSS,)}-${__threadNum}-${__counter(FALSE,seq)}
```

- `__Random` ไม่รับประกันว่าไม่ซ้ำ ถ้าต้อง unique ให้ใช้ `__UUID` หรือสูตรด้านบน
- ถ้ารัน distributed (หลาย engine) ทั้ง counter และ threadNum จะซ้ำข้ามเครื่อง ให้เติม `${__machineName}` หรือใช้ `__UUID`
- ถ้าต้องการข้อมูลจริงจาก master data ให้ใช้ **CSV Data Set Config**

---

## 5. คำสั่งรันและการตั้งค่าสำหรับ 5.6.3

**Linux / macOS**

```
jmeter -v

JVM_ARGS="-Xms2g -Xmx4g" jmeter -n -t test.jmx \
  -l results/result.jtl \
  -j results/jmeter.log \
  -Jthreads=50 -Jrampup=30 -Jduration=300 -Jenv=uat -Japi.secret=xxxx \
  -e -o results/report
```

**Windows**

```
set JVM_ARGS=-Xms2g -Xmx4g
jmeter.bat -n -t test.jmx -l results\result.jtl -j results\jmeter.log ^
  -Jthreads=50 -Jrampup=30 -Jduration=300 -Jenv=uat -e -o results\report
```

**สร้าง Report จากไฟล์ผลที่มีอยู่แล้ว**

```
jmeter -g results/result.jtl -o results/report
```

- โฟลเดอร์ `-o` ต้องว่างหรือยังไม่มี และควรลบ `result.jtl` เก่าก่อนรันใหม่ ไม่เช่นนั้น report จะรวมข้อมูลรอบก่อน
- ใน Thread Group ใส่ `${__P(threads,10)}`, `${__P(rampup,30)}`, `${__P(duration,300)}` โดยติ๊ก **Specify Thread lifetime** และตั้ง Loop Count เป็น Infinite
- ถ้าต้องควบคุม TPS ด้วย Timer ใน 5.6.3 ใส่ตัวแปรในช่อง throughput ของ Constant Throughput Timer และ Precise Throughput Timer ได้แล้ว เช่น `${__P(tps,60)}` (Constant Throughput Timer หน่วยเป็น samples ต่อนาที)

---

## 6. Best Practices

- **JSR223:** เลือก Language `groovy` และติ๊ก *Cache compiled script if available* ห้ามเขียน `${var}` ลงในตัวสคริปต์ ให้ใช้ `vars.get('var')` เสมอ
- `vars.put`**:** รับเฉพาะ String ถ้าจะเก็บ object ให้ใช้ `vars.putObject`
- **Thread number:** `__threadNum` เริ่มที่ 1 แต่ `ctx.getThreadNum()` ใน JSR223 เริ่มที่ 0
- **ตรวจก่อนยิงจริง:** ใช้ *Debug Sampler* + *View Results Tree* ที่ 1 thread แล้วปิด Listener ที่ไม่จำเป็นก่อนรัน load
- **Load test:** รันแบบ CLI (ไม่ใช้ GUI) เสมอ
- **Timezone:** `__time` ใช้เวลาเครื่องที่รัน ถ้า API ต้องการ UTC ให้ใช้ Groovy `java.time.Instant.now().toString()`

---
