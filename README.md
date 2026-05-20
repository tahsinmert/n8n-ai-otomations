# n8n AI Otomations / n8n AI Automations

**TR:** n8n için gelişmiş AI ajanları, otomasyon workflow'ları ve üretime hazır şablonlar.  
**EN:** Advanced n8n AI agents, automation workflows, and production-ready templates.

**Automation library package created, organized, documented and maintained by:** Tahsin Mert Mutlu  
**Upstream attribution:** This repository was reorganized from the public `lucaswalter/n8n-ai-automations` workflow collection. Original upstream workflow authorship remains credited where applicable.

## Repository Description / Repository Açıklaması

**TR:** n8n ile Gmail, WhatsApp, içerik üretimi, reklam kreatifi, web scraping, lead generation, video üretimi ve AI ajanları kurmak için profesyonel otomasyon kütüphanesi.  
**EN:** A professional automation library for building n8n AI agents across Gmail, WhatsApp, content production, ad creative, web scraping, lead generation, video generation, and AI-powered operations.

## What Is Inside / İçerik

**TR:** Bu repo, Tahsin Mert Mutlu tarafından profesyonel bir n8n AI otomasyon kütüphanesi olarak oluşturulmuş, düzenlenmiş ve dokümante edilmiştir. n8n'e doğrudan import edilebilen JSON workflow dosyalarından oluşur. Dosyalar daha okunabilir, aranabilir ve ölçeklenebilir bir isimlendirme standardı ile yeniden düzenlenmiştir.  
**EN:** This repo contains import-ready n8n JSON workflow files. The files have been renamed with a clearer, searchable, and scalable naming standard.

## Naming Standard / İsimlendirme Standardı

| Prefix | Meaning / Anlam | Usage / Kullanım |
| --- | --- | --- |
| `agent__` | AI agent / AI ajanı | Long-running or conversational agent workflows |
| `workflow__` | End-to-end automation / Uçtan uca otomasyon | Complete business or content automation systems |
| `tool__` | Reusable tool / Yeniden kullanılabilir araç | Sub-workflows used by agents or larger automations |

## Quick Start / Hızlı Başlangıç

1. Open n8n and choose **Import from File**.
2. Select the JSON workflow you want to use.
3. Open every credential node and connect your own API keys.
4. Review prompts, webhooks, database targets, Google Sheets, Slack channels and email addresses before activation.
5. Run the workflow manually once, inspect the execution log, then activate it.

**TR not:** Workflow'ları aktif etmeden önce tüm credential, webhook, e-posta, Slack, Google Drive/Sheets ve API node'larını kendi ortamınıza göre kontrol edin.  
**EN note:** Before activating any workflow, review every credential, webhook, email, Slack, Google Drive/Sheets and API node for your own environment.

## Workflow Catalog / Workflow Kataloğu

| Type | File | EN Purpose | TR Amaç |
| --- | --- | --- | --- |
| Agent | `agent__ai-web-developer-site-rebuild.json` | Scrape websites, write PRDs and support AI website rebuild workflows. | Web sitelerini tarar, PRD üretir ve AI destekli site yenileme akışlarını destekler. |
| Agent | `agent__auto-repair-gmail-quote-intake.json` | Process auto repair quote emails and collect missing customer details. | Oto servis teklif e-postalarını işler ve eksik müşteri bilgilerini toplar. |
| Agent | `agent__dental-practice-voice-scheduler.json` | Voice scheduling assistant for dental appointment operations. | Diş kliniği randevu operasyonları için sesli planlama ajanı. |
| Agent | `agent__gmail-ai-inbox-triage-and-reply.json` | AI Gmail triage, categorization and response drafting. | Gmail gelen kutusu sınıflandırma, önceliklendirme ve yanıt taslağı oluşturma. |
| Agent | `agent__marketing-team-voice-operator.json` | Voice-controlled marketing operations agent with reusable content tools. | İçerik araçlarını kullanan ses kontrollü pazarlama operasyon ajanı. |
| Agent | `agent__twitter-x-keyword-reply-operator.json` | Monitor Twitter/X keywords and generate contextual replies. | Twitter/X anahtar kelimelerini izler ve bağlamsal yanıtlar üretir. |
| Agent | `agent__whatsapp-hospitality-concierge.json` | WhatsApp AI chatbot for hospitality customer conversations. | Konaklama sektörü müşteri görüşmeleri için WhatsApp AI chatbot. |
| Tool | `tool__ai-newsletter-writer.json` | Generate structured AI newsletters from selected stories. | Seçilen haberlerden yapılandırılmış AI newsletter üretir. |
| Tool | `tool__brand-image-generation.json` | Generate brand-aligned marketing images. | Marka uyumlu pazarlama görselleri üretir. |
| Tool | `tool__email-research-report-delivery.json` | Convert research into formatted email reports. | Araştırma çıktısını formatlı e-posta raporuna dönüştürür. |
| Tool | `tool__firecrawl-url-content-extractor.json` | Extract clean content from a target URL with Firecrawl. | Firecrawl ile hedef URL'den temiz içerik çıkarır. |
| Tool | `tool__newsletter-to-short-form-script.json` | Convert newsletter content into short-form video scripts. | Newsletter içeriğini kısa video senaryolarına dönüştürür. |
| Tool | `tool__newsletter-to-twitter-x-thread.json` | Convert newsletter content into Twitter/X thread drafts. | Newsletter içeriğini Twitter/X thread taslaklarına dönüştürür. |
| Tool | `tool__talking-avatar-video-generation.json` | Generate talking-avatar videos from scripts. | Senaryolardan konuşan avatar videoları üretir. |
| Tool | `tool__website-map-and-scrape.json` | Map and scrape websites for downstream AI analysis. | AI analizi için web sitelerini haritalar ve tarar. |
| Tool | `tool__website-redesign-prd-writer.json` | Write website redesign PRDs from scraped content. | Taranan içerikten web sitesi yenileme PRD'si yazar. |
| Workflow | `workflow__ai-news-data-ingestion.json` | Ingest and score AI news from multiple sources. | Birden fazla kaynaktan AI haberlerini toplar ve skorlar. |
| Workflow | `workflow__ai-newsletter-editorial-generator.json` | Build complete editorial newsletters from ingested AI news. | Toplanan AI haberlerinden eksiksiz editoryal newsletter oluşturur. |
| Workflow | `workflow__calorie-app-image-nutrition-backend.json` | Analyze food images and return calorie/nutrition estimates. | Yemek görsellerini analiz eder ve kalori/besin tahmini döndürür. |
| Workflow | `workflow__facebook-ugc-competitor-ad-remix.json` | Analyze competitor UGC ads and generate adapted creative prompts. | Rakip UGC reklamlarını analiz eder ve uyarlanmış kreatif promptlar üretir. |
| Workflow | `workflow__firecrawl-website-email-scraper.json` | Scrape a website for public email addresses. | Web sitesindeki herkese açık e-posta adreslerini tarar. |
| Workflow | `workflow__insurance-lawyer-lead-generation.json` | Find, qualify and prepare outreach for insurance lawyer leads. | Sigorta hukuku lead'lerini bulur, değerlendirir ve outreach hazırlar. |
| Workflow | `workflow__llm-ready-web-scraping-pipeline.json` | Convert web content into LLM-ready structured output. | Web içeriğini LLM'e hazır yapılandırılmış çıktıya dönüştürür. |
| Workflow | `workflow__local-news-podcast-generator.json` | Generate local news podcast scripts and audio-ready content. | Yerel haber podcast senaryoları ve ses üretimine hazır içerik oluşturur. |
| Workflow | `workflow__meta-ads-audit-sales-deck-generator.json` | Audit Meta ads and generate sales-deck style presentation output. | Meta reklamlarını denetler ve satış sunumu çıktısı üretir. |
| Workflow | `workflow__nano-banana-ad-creative-generator.json` | Generate ad creative with Google's Nano Banana image model. | Google Nano Banana görsel modeliyle reklam kreatifi üretir. |
| Workflow | `workflow__nano-banana-facebook-ad-remix-generator.json` | Rebuild Facebook ad concepts into new brand-specific creatives. | Facebook reklam fikirlerini yeni marka odaklı kreatiflere dönüştürür. |
| Workflow | `workflow__nano-banana-static-ad-variation-lab.json` | Generate structured static ad variations for testing. | Test için yapılandırılmış statik reklam varyasyonları üretir. |
| Workflow | `workflow__seo-optimized-listicle-article-publisher.json` | Create SEO-ready listicle articles from research. | Araştırmadan SEO uyumlu liste makaleleri üretir. |
| Workflow | `workflow__short-form-news-video-script-generator.json` | Generate short-form news video scripts for social platforms. | Sosyal platformlar için kısa haber video senaryoları üretir. |
| Workflow | `workflow__sora2-consistent-character-ugc-ads.json` | Generate consistent-character UGC ad prompts and assets. | Tutarlı karakterli UGC reklam promptları ve varlıkları üretir. |
| Workflow | `workflow__sora2-ecommerce-ugc-video-generator.json` | Generate eCommerce UGC video concepts with Sora 2. | Sora 2 ile e-ticaret UGC video konseptleri üretir. |
| Workflow | `workflow__twitter-x-apify-scraping-to-sheets.json` | Scrape Twitter/X data with Apify and save it to sheets. | Apify ile Twitter/X verisi tarar ve sheet'lere kaydeder. |
| Workflow | `workflow__veo31-product-photo-animator.json` | Animate eCommerce product photos with Veo 3.1. | Veo 3.1 ile e-ticaret ürün fotoğraflarını animasyonlaştırır. |
| Workflow | `workflow__veo3-viral-vlog-video-generator.json` | Generate AI-scripted viral vlog video workflows with Veo 3. | Veo 3 ile AI senaryolu viral vlog video workflow'ları üretir. |
| Workflow | `workflow__viral-short-form-video-reverse-engineer.json` | Reverse-engineer viral short-form videos into production prompts. | Viral kısa videoları üretim promptlarına tersine mühendislikle dönüştürür. |
| Workflow | `workflow__viral-youtube-video-clipper.json` | Find and export high-potential short clips from YouTube videos. | YouTube videolarından yüksek potansiyelli kısa klipleri bulur ve dışa aktarır. |
| Workflow | `workflow__youtube-to-social-content-repurposing.json` | Repurpose YouTube videos into Twitter/X and LinkedIn content. | YouTube videolarını Twitter/X ve LinkedIn içeriklerine dönüştürür. |

## Common Integrations / Yaygın Entegrasyonlar

These workflows may require one or more of the following services depending on the file:

- n8n
- OpenAI
- Google Gemini
- Anthropic Claude
- Firecrawl
- Apify
- Google Sheets, Drive, Gmail and Calendar
- Slack
- ElevenLabs
- HeyGen
- Gamma
- Sora / Veo compatible video generation APIs
- Twitter/X monitoring providers

## Import Safety Checklist / Güvenli Import Kontrol Listesi

- Remove sample credentials before sharing modified workflows.
- Replace all webhook URLs, emails, sheet IDs, folder IDs and Slack channel IDs.
- Run every workflow manually before activating production triggers.
- Review AI prompts for brand voice, legal compliance and platform policy fit.
- Add rate limits and error branches before using high-volume automations.

## Suggested GitHub Topics / Önerilen GitHub Topic'leri

`n8n`, `n8n-workflows`, `n8n-automation`, `ai-automation`, `ai-agents`, `workflow-automation`, `generative-ai`, `openai`, `gemini`, `claude`, `firecrawl`, `apify`, `marketing-automation`, `content-automation`, `gmail-automation`, `whatsapp-chatbot`, `lead-generation`, `video-generation`, `web-scraping`, `automation-templates`

## Attribution / Atıf

**TR:** Bu repository paketi, iki dilli dokümantasyon, isimlendirme sistemi ve bakım yapısı Tahsin Mert Mutlu tarafından oluşturulmuştur. Workflow JSON dosyalarının orijinal kaynak koleksiyonu `lucaswalter/n8n-ai-automations` reposundan alınmış ve upstream sahipliği/atıfları korunmuştur.  
**EN:** This repository package, bilingual documentation, naming system and maintenance structure were created by Tahsin Mert Mutlu. The original workflow JSON collection was sourced from `lucaswalter/n8n-ai-automations`, and upstream ownership/attribution is preserved.

## License / Lisans

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). New repository documentation, metadata, naming and curation work are licensed as stated there. Third-party workflow files remain subject to their original ownership and permissions.
