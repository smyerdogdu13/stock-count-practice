#002 NEDEN BÜTÜN DEĞİŞİMLER PULL REQUEST'E İHTİYAÇ DUYUYOR?


##Context

PR olmadan direkt main dalına kaydedilirse kontrol olmadığı için yanlışlıklar olabilir.


##Decision 

Değişiklikleri ana branch üzerinde değil kendi oluşturduğumuz branch üzerinde yapıp PR göndeririz.Onaylanırsa merge edilir ve main branch değişimi almış olur.


##Consequences 

Değişimler kontrol sonrası merge edilir.
Dokümanlar değişiklik ile uyumludur.
Her şey izlenebilir ve takip edilebilir.
Kötü tarafı:daha fazla zaman gerekir.
