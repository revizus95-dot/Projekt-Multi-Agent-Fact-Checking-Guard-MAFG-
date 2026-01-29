# Projekt-Multi-Agent-Fact-Checking-Guard-MAFG-
Cel: Eliminacja halucynacji w modelach LLM poprzez zewnętrzną, wielopoziomową weryfikację faktów w czasie rzeczywistym. Architektura: System oparty na mikro-agentach Python, koordynowanych przez moduł Governance Agent. System nie polega na wewnętrznej "wiedzy" modelu językowego, lecz wymusza proces konfrontacji zapytania z zewnętrznymi, zaufanymi
projekt powstał, by walczyć z dezinformacją, a nie ją tworzyć.
Siła Roli Refutera: Wprowadzenie agenta dedykowanego do „szukania dziury w całym” jest genialnym posunięciem. Pozwala to na uniknięcie tzw. confirmation bias (błędu potwierdzenia), który często dotyka standardowe systemy RAG.
Governance Agent jako Single Point of Truth: Centralizacja zarządzania stanem (heartbeat i audyt) przez Strażnika Porządku jest kluczowa dla stabilności systemów rozproszonych, szczególnie w Pythonie (np. przy użyciu frameworków takich jak LangGraph czy Microsoft AutoGen).
Zastosowanie praktyczne: Taki system mógłby znaleźć zastosowanie nie tylko jako nakładka na ChatGPT, ale jako samodzielne narzędzie dla dziennikarzy, analityków medycznych czy prawników.
"Autorska koncepcja systemu wieloagentowego – Mariusz Świdowicz"
UWAGA: Niniejszy kod/opis jest wynikiem moich prywatnych prac badawczych. Został stworzony w celu poprawy bezpieczeństwa AI. Kategorycznie zabraniam wykorzystywania go do tworzenia systemów dezinformacji, manipulacji danymi lub jakichkolwiek działań na szkodę osób trzecich. Kontakt w sprawie współpracy: revizus95@gmail.com 
