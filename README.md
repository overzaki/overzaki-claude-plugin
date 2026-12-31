# OverZaki

Find stock shortages, compare collected sales and check which storefront version is live. Ask in English or Arabic. Each connection covers one OverZaki store.

## Connect a store

Add the plugin, open **Connectors** and select **Connect** next to OverZaki. Sign in on the OverZaki dashboard with your owner account, choose a store with MCP access and review the permissions. Keep your password and access tokens out of chat.

Read access is enough for all three examples.

| Skill | Try asking |
| --- | --- |
| Inventory | Which active products are out of stock? Show up to five names and SKUs. |
| Sales | Compare collected sales by channel and currency over the last 30 days. Which three products sold the most units? |
| Storefront | Which revision is live and which is a draft? Leave both unchanged. |

## ربط متجرك

بعد إضافة OverZaki، افتح **Connectors** واضغط **Connect**. سجّل دخولك بحساب المالك في لوحة OverZaki، واختر متجرًا مفعّلًا فيه MCP. راجع الصلاحيات قبل الموافقة. تكفي صلاحية القراءة لتجربة هذه الأسئلة.

- ما المنتجات النشطة التي نفدت من المخزون؟ اعرض اسم كل منتج ورمزه إن وُجد.
- قارن المبيعات المحصّلة حسب القناة والعملة خلال آخر ٣٠ يومًا. ما أكثر ثلاثة منتجات مبيعًا بالوحدات؟
- ما نسخة التصميم المنشورة حاليًا؟ وهل توجد مسودة أحدث؟ اترك النسختين كما هما.

## Access and data

Claude sends the inputs needed for each tool call to OverZaki, such as a product name, reporting dates or a draft revision. OverZaki returns the matching store data to Claude. If you enable editing, tool inputs can also include catalog data and storefront files. Catalog changes can appear immediately. Previewing a draft requires editing access. Publishing a design requires separate permission and approval of the specific revision.

يرسل Claude إلى OverZaki مدخلات الأداة، مثل اسم المنتج أو فترة التقرير أو رقم المسودة، ويستلم نتائجها من المتجر المرتبط. عند تفعيل التعديل، قد تشمل المدخلات بيانات المنتجات وملفات التصميم. قد تظهر تعديلات الكتالوج فورًا. تتطلب معاينة المسودة صلاحية التعديل، ويتطلب نشر التصميم صلاحية إضافية وموافقتك على النسخة المحددة.

[Setup and troubleshooting · دليل الربط](https://dash.overzaki.com/claude-connector.html) · [Privacy · الخصوصية](https://dash.overzaki.com/claude-privacy.html) · [Support · الدعم](https://www.overzaki.com/en/contact-us)
