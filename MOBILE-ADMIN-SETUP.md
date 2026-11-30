# मोबाइल Admin Panel सेटअप (GitHub Pages + Supabase)

## समावेश
- `admin.html`: मोबाइलमै लगइन गरी सूचना, समाचार, कार्यक्रम, फोटो र भिडियो थप्ने/हटाउने प्यानल।
- `config.js`: Supabase URL र anon key राख्ने फाइल।
- `supabase-setup.sql`: Database, सार्वजनिक पढ्ने अनुमति र सुरक्षित authenticated upload policies।
- `index.html`: प्रकाशित सूचना/कार्यक्रम, दानदाता र फोटो स्वतः देखाउने। पछिल्लो फोटो Home Page को मुख्य भागमा पनि देखिन्छ; पछिल्ला ५ फोटो Home Page मा र सबै फोटो Gallery मा देखिन्छन्।

## एकपटक गर्नुपर्ने सेटअप
1. https://supabase.com मा project बनाउनुहोस्।
2. Project Settings → API बाट Project URL र `anon` / publishable key аваад `config.js` मा राख्नुहोस्। `service_role` / secret key लाई कहिल्यै GitHub वा browser मा नराख्नुहोस्।
3. Supabase → SQL Editor मा `supabase-setup.sql` को सबै SQL चलाउनुहोस्।
4. Supabase → Authentication → Users बाट Admin इमेल र बलियो पासवर्ड भएको user सिर्जना गर्नुहोस्। Public sign-up बन्द राख्नुहोस्।
5. ZIP भित्रका सबै फाइल/फोल्डर GitHub repository को root मा upload/replace गरी commit गर्नुहोस्।
6. वेबसाइटमा `/admin.html` खोल्नुहोस् र Admin user बाट login गर्नुहोस्।

## प्रयोग
मोबाइलमा Admin login → सामग्रीको प्रकार छान्नुहोस्। दानदाता/सहयोगी छान्दा नाम, रकम र समर्पण विवरण भरेर प्रकाशित गर्नुहोस्; नामावली Home Page को दानदाता खण्डमा स्वतः देखिन्छ। फोटो छान्दा एकै पटक ५ वटासम्म फोटो अपलोड गर्न सकिन्छ। सूचना/कार्यक्रम र फोटो पनि सार्वजनिक वेबसाइटमा स्वतः देखिन्छन्।

## सुरक्षा/सीमा
- Supabase anon/publishable key सार्वजनिक हुन मिल्छ; सुरक्षा RLS policies र authenticated session ले दिन्छ। Secret/service-role key प्रयोग नगर्नुहोस्।
- Admin user तपाईंले Supabase Dashboard बाट मात्र बनाउनुहोस्; sign-up खुला नराख्नुहोस्।
- हाल Admin बाट सूचना/कार्यक्रम/फोटो/भिडियो थप्ने र पोस्ट हटाउने सुविधा छ। भजन/आरतीका अडियो फाइलहरू अहिले मूल वेबसाइटमा जस्ताको तस्तै छन्।
- फाइल अपलोड सीमा ५० MB छ। ठूला भिडियो YouTube मा राखेर लिंक प्रयोग गर्नु राम्रो हुन्छ।


दानदाता नामावली: Supabase Dashboard को SQL Editor मा `supabase-setup.sql` को नयाँ दानदाता तालिकासम्बन्धी SQL पनि चलाउनुहोस्। त्यसपछि Admin Panel मा “दानदाता / सहयोगीको नाम थप्नुहोस्” बाट नाम र रकम थप्न सकिन्छ। वेबसाइटमा दानदाता सूची स्वतः देखिन्छ।
