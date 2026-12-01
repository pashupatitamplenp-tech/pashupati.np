# पशुपति मन्दिर धादिङ वेबसाइट

## समावेश गरिएका सामग्री
- `index.html` — वेबसाइटको मुख्य पृष्ठ
- `images/temple.jpg` — तपाईंले पठाउनुभएको मन्दिरको फोटो
- `audio/pashupati-bhajan.mp3` — भजन अडियो
- `audio/shiva-aarti.m4a` — आरती अडियो
- `videos/shiva-bhajan-video.mp4` — तपाईंले पठाउनुभएको शिव भजन भिडियो

## GitHub Pages मा राख्ने तरिका
1. ZIP extract गर्नुहोस्।
2. GitHub मा `pashupati-temple-dhading` repository खोल्नुहोस्।
3. ZIP भित्रका `index.html`, `images`, `audio`, `videos` लाई repository को मुख्य (root) भागमा upload गर्नुहोस्।
4. पुरानो `index.html` replace गरेर commit गर्नुहोस्।
5. केही मिनेटपछि वेबसाइट refresh गर्नुहोस्।

सबै फोल्डर र फाइलको नाम जस्ताको तस्तै राख्नुहोस्, नत्र फोटो/अडियो/भिडियो नदेखिन वा नबज्न सक्छ।

## Live प्रसारण
YouTube/Facebook Live का वास्तविक लिंक अझै दिइएको छैन, त्यसैले ती ठाउँमा अहिले जानकारी/placeholder नै देखिन्छ। Live link पाएपछि थप्न सकिन्छ।


दानदाता नामावली: Supabase Dashboard को SQL Editor मा `supabase-setup.sql` को नयाँ दानदाता तालिकासम्बन्धी SQL पनि चलाउनुहोस्। त्यसपछि Admin Panel मा “दानदाता / सहयोगीको नाम थप्नुहोस्” बाट नाम र रकम थप्न सकिन्छ। वेबसाइटमा दानदाता सूची स्वतः देखिन्छ।


## यस अपडेटमा थपिएका/सच्याइएका कुरा
- पठाइएको मन्दिरको फोटो मुख्य ब्यानर र Admin Panel को पृष्ठभूमिमा राखिएको छ।
- मुख्य पृष्ठको नक्सा Google Maps embed गरिएको छ।
- दानदाता सूचीमा नाम र रकम मात्र; Admin बाट सम्पादन र हटाउने सुविधा।
- सूचना/समाचार, धार्मिक सेवा, फोटो ग्यालरी र Facebook Live लिंकका छुट्टाछुट्टै भागहरू राखिएका छन्।
- सम्पर्क इमेल: pashupatitemple.np.np@gmail.com

## ध्यान दिनुहोस्
GitHub Pages मा अपलोड गर्न ZIP extract गरी भित्रको `pashupati-mobile-admin` फोल्डरका सबै सामग्री repository को root मा राख्नुहोस्। Admin Login का लागि यसै प्याकेजको `supabase-setup.sql` Supabase SQL Editor मा चलाउनुहोस्। Supabase Storage मा `temple-media` नामको public bucket आवश्यक छ।
