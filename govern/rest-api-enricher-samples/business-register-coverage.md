---
title: Business register coverage
url: https://documentation.cluedin.net/govern/rest-api-enricher-samples/business-register-coverage
content_type: reference
section: Govern & improve > REST API enricher samples
---

# Business register coverage

> reference: Facts, options, APIs.

This page lists every company register on [OpenCorporates' list of registers](https://opencorporates.com/registers), and shows how you can enrich golden records from it in CluedIn:

- **Sample** – there is a [REST API enricher sample](https://documentation.cluedin.net/govern/rest-api-enricher-samples.md) for the register (or for an official source that holds the same companies).
- **Enricher** – a packaged enricher already covers it.
- **Not supported** – the register has no official per-company API that the REST API enricher can call, so no sample can be written. The notes say why: typically the register offers only a web search (often with a CAPTCHA), bulk file downloads, a SOAP or XML-only service, or paid access through resellers.

Every register was checked in December 2026. Registers can add APIs at any time, so a register marked **Not supported** may have one later. For registers without an API, the [OpenCorporates](https://documentation.cluedin.net/govern/enrichment/open-corporates.md) enricher or another commercial data provider may cover the same companies.

In total: 57 registers have a sample, 3 are covered by an enricher, and 247 are not supported.

| Jurisdiction | Register | Status | Notes |
| ------------ | -------- | ------ | ----- |
| Abu Dhabi (UAE) | Abu Dhabi Chamber of Commerce and Industry- Online Commercial Directory | Not supported | No official per-company API found for this emirate's register: chamber directories and the economic department licence lookups are HTML-only portals; the federal National Economic Register (ner.economy.ae) is also web-only. (Only Dubai DED publishes licence/commerce-registry data via Dubai Pulse API.). |
| Afghanistan | Afghanistan Central Business Registry | Not supported | ACBR/MoCI register is a paper/web-form office process; no public online lookup API. |
| Ajman (UAE) | Ajman Chamber of Commerce and Industry- Commercial Register | Not supported | No official per-company API found for this emirate's register: chamber directories and the economic department licence lookups are HTML-only portals; the federal National Economic Register (ner.economy.ae) is also web-only. (Only Dubai DED publishes licence/commerce-registry data via Dubai Pulse API.). |
| Alabama (US) | Secretary of State's Government Records | Not supported | Only HTML business entity search at sos.alabama.gov; bulk data by purchase; no API. |
| Alaska (US) | Alaska Department of Commerce | Not supported | HTML corporations search plus downloadable CSV database file only; no per-company API. |
| Albania | Albania National Registration Center | Not supported | QKB/NBC (qkb.gov.al / e-albania.al) offers only an HTML search and paid extracts; no documented public API. |
| Alberta (Canada) | Corporate Registry Office | Not supported | Corporate Registry searches only via paid registry agents (CORES); no public API. |
| Algeria | National Commercial Registry Center | Not supported | CNRC offers only an HTML search (sidjilcom.cnrc.dz) behind a web form; no documented API. |
| Angola | Central Register of Social Denominations | Not supported | Guiché Único/Ficheiro Central de Denominações Sociais: only web forms for name certificates; no API. |
| Anhui (China) | Anhui Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Antigua and Barbuda | Intellectual Property and Commerce Office | Not supported | IPCO has a basic HTML online registry search; no API. |
| Argentina | Inspección General de Justicia | Not supported | IGJ data on datos.jus.gob.ar CKAN: only 'Muestreo' (sample) resources are in the datastore, full register is a semi-annual ZIP bulk download; AFIP padrón is SOAP with a client certificate. |
| Arizona (US) | Arizona Corporation Commission | Not supported | Arizona Corporation Commission eCorp / Arizona Business Center is an HTML search; no documented public API. |
| Arkansas (US) | Business & Commercial Services | Not supported | HTML business entity search only; no API. |
| Armenia | Electronic Register Government of Armenia | Not supported | E-register.moj.am is an HTML search portal; full data is a per-request state-duty extract; no published API. |
| Australia | Australian Securities and Investment Commission (ASIC) | Sample: [ASIC company dataset](https://documentation.cluedin.net/govern/rest-api-enricher-samples/asic-australia.md); also [ABN Lookup](https://documentation.cluedin.net/govern/rest-api-enricher-samples/abn-lookup-australia.md) |  |
| Australia | Office of the Registrar of Indigenous Corporations (ORIC) | Sample: [ORIC](https://documentation.cluedin.net/govern/rest-api-enricher-samples/oric-australia.md) |  |
| Austria | Federal Ministry of Justice, Company Register | Not supported | Free HVD Firmenbuch web service exists (JustizOnline, free API key via ID Austria, X-API-KEY) but it is SOAP/XML only; unsuitable without an XML parser. |
| Azerbaijan | The Ministry of Taxes of Azerbaijan Republic - State Register of Commercial Entities | Not supported | E-taxes.gov.az offers only an HTML register search; no public API. |
| Bahamas | Registrar General's Department | Not supported | Registrar General's online registry is an HTML search portal requiring login for details; no API. |
| Bahrain | Ministry of Industry & Commerce | Not supported | Sijilat CR lookup is an HTML portal; any API is for registered government/partner integrations only. |
| Bangladesh | Office of the Registrar of Joint Stock Companies and Firms | Not supported | RJSC name search/registration is an HTML portal (roc.gov.bd); no API. |
| Barbados | Corporate Affairs and Intellectual Property Office | Not supported | CAIPO online registry is an HTML search; no API. |
| Beijing (China) | Beijing Municipal AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Belarus | Ministry of Justice - Unified State Register of Legal Entities and Individual Entrepreneurs | Not supported | The EGR web services could not be reached or verified; sanctions may also apply. |
| Belgium | Federale Overheidsdienst Economie, K.M.O., Middenstand en Energie | Sample: [VKBO (Flanders only)](https://documentation.cluedin.net/govern/rest-api-enricher-samples/vkbo-belgium.md) | Only enterprises with a Flemish address; the national KBO/BCE offers only SOAP and bulk files. |
| Belize | IBCR Belize - International Business Companies Registry | Not supported | IBC registry (BCCAR/Vistra-run) is private, login-only for registered agents; no public API. |
| Benin | Chamber of Commerce and Industry | Not supported | RCCM/guichet unique (monentreprise.bj) is a formalities portal; no lookup API. |
| Bermuda | Bermuda Registrar of Companies | Not supported | Registrar of Companies search is HTML only (registrarofcompanies.gov.bm); no API. |
| Bhutan | Ministry of Economic Affairs | Not supported | Ministry business licence search is HTML (G2C); no documented API. |
| Bolivia | Trade Register Bolivia | Not supported | SEPREC (former Fundempresa) offers HTML search/paid certificates; no public API. |
| Bosnia and Herzegovina | Registers of Business Entities in Bosnia and Herzegovina | Not supported | Bizreg.pravosudje.ba and entity-level court registers are HTML search only; no public API. |
| Botswana | Ministry of Trade and Industry | Not supported | CIPA ORBS online system is HTML/login-based; no public API. |
| Brazil | Cadastro Nacional da Pessoa Jurídica | Sample: [CNPJ](https://documentation.cluedin.net/govern/rest-api-enricher-samples/cnpj-brazil.md) |  |
| British Columbia (Canada) | British Columbia Corporate Registry | Sample: [OrgBook BC](https://documentation.cluedin.net/govern/rest-api-enricher-samples/orgbook-british-columbia.md) |  |
| Brunei Darussalam | Attorney General's Chambers - Registries' Division | Not supported | ROCBN online search is HTML (paid extracts); no API. |
| Bulgaria | Ministry of Justice Registry Agency | Not supported | Commercial Register (portal.registryagency.bg) is a web portal; open data is bulk daily files on data.egov.bg; no documented public per-company API (JSON calls behind the portal are undocumented/unofficial). |
| Burkina Faso | Centre des Formalités de Entreprise (CEFORE) | Not supported | CEFORE/RCCM is a formalities office; no online lookup API. |
| Burundi | Burundi Investment Promotion Agency (API) | Not supported | API (Agence de Promotion des Investissements) has no online company register lookup. |
| Cape Verde | Cabo Verde Commercial Register | Not supported | Registo Comercial lookups via Casa do Cidadão HTML/paid certificates; no API. |
| California (US) | California Secretary of State | Not supported | The Secretary of State API is open to government agencies only, and its response format is not published. |
| Cambodia | Ministry of Commerce | Not supported | MoC online business registration (businessregistration.moc.gov.kh) is an HTML search; no public API. |
| Cameroon | Chamber of Commerce, Industry, Mines and Crafts (CCIMA) | Not supported | CCIMA/RCCM is not available as an online queryable register; no API. |
| Canada | Corporations Canada | Sample: [Corporations Canada](https://documentation.cluedin.net/govern/rest-api-enricher-samples/corporations-canada.md) |  |
| Central African Republic | Guichet Unique de formalité des Entreprises (GUFE), Commercial Registry (Tribunal) | Not supported | GUFE/commercial tribunal register is paper-based; no online register. |
| Chad | Service d’Enregistrement, des Domaines et du Timbre, Company Register | Not supported | Company register is paper-based; no online register. |
| Chile | Registrar of Companies and Societies | Not supported | Registro de Empresas y Sociedades data on datos.gob.cl is per-year 'constituciones' CSV files (only some years datastore-enabled) - bulk, transaction-based, not a per-company lookup; the RES site itself is HTML. |
| China | State Administration for Industry and Commerce (AIC), Enterprise Registry | Not supported | National Enterprise Credit Information Publicity System is captcha/session protected HTML; no official open API. |
| Chongqing (China) | Chongqing Municipal AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Colombia | Single Business Register (RUE), Colombian Chambers of Commerce | Sample: [RUES](https://documentation.cluedin.net/govern/rest-api-enricher-samples/rues-colombia.md) |  |
| Colorado (US) | Business Division of the Secretary of State’s office & Colorado Information Marketplace | Sample: [Colorado Secretary of State](https://documentation.cluedin.net/govern/rest-api-enricher-samples/sos-colorado.md) |  |
| Comoros | Commercial Court Registry | Not supported | Commercial court registry is paper-based; no online register. |
| Democratic Republic of the Congo | Commercial Registry | Not supported | Guichet Unique/RCCM has no online queryable register API. |
| Congo | Clerk’s Office of the Court - Commercial Registrar | Not supported | Commercial registry at court clerk's office; no online register. |
| Connecticut (US) | Secretary of the State's Commercial Recording Division | Sample: [Connecticut Secretary of the State](https://documentation.cluedin.net/govern/rest-api-enricher-samples/sots-connecticut.md) |  |
| Costa Rica | National Registry | Sample: [Ministerio de Hacienda](https://documentation.cluedin.net/govern/rest-api-enricher-samples/hacienda-costa-rica.md) | Tax administration record; the Registro Nacional has no API. |
| Croatia | Croatian Chamber of Commerce | Sample: [Court Register](https://documentation.cluedin.net/govern/rest-api-enricher-samples/sudreg-croatia.md) |  |
| Cyprus | Cyprus Department of Registrar of Companies and Official Receiver | Not supported | DRCOR search (efiling.drcor.mcit.gov.cy) is HTML; open data is bulk CSV on data.gov.cy (Drupal portal, no CKAN datastore query API found). |
| Czech Republic | Public Register, Ministry of Justice | Sample: [ARES](https://documentation.cluedin.net/govern/rest-api-enricher-samples/ares-czech-republic.md) |  |
| Côte d'Ivoire | Trade and Personal Property Credit Register | Not supported | RCCM/CEPICI: no public online lookup API. |
| Delaware (US) | Division of Corporations, Department of State | Not supported | Division of Corporations entity search is HTML with CAPTCHA; status/detail via paid registered agents; no API. |
| Denmark | Central Business Register, Danish Business Authority | Enricher: [CVR](https://documentation.cluedin.net/govern/enrichment/cvr.md) |  |
| District of Columbia (US) | Department of Consumer and Regulatory Affairs | Not supported | CorpOnline (DLCP, formerly DCRA) HTML search behind login; opendata.dc.gov only has business licenses; no API. |
| Djibouti | Djibouti Chamber of Commerce | Not supported | Chamber of Commerce register not online as a queryable API. |
| Dominica | The Companies and Intellectual Property Office, Commercial Registry | Not supported | CIPO online registry is HTML; no API. |
| Dominican Republic | National Office of Industrial Property | Not supported | ONAPI trade-name search is HTML only; DGII RNC consultation is HTML (plus bulk TXT download), no official JSON API. |
| Dubai (UAE) | Dubai Chamber of Commerce and Industry- Commercial Directory | Not supported | Dubai Pulse publishes DED licence data, but its documentation could not be reached to confirm the query format. |
| Ecuador | Superintendency of Companies | Not supported | Supercias company portal is HTML (captcha) with bulk downloads; no official per-company API. |
| Egypt | General Authority for Free Zones and Investment (GAFI), Commercial Registry | Not supported | GAFI/commercial registry: no public online lookup API. |
| El Salvador | El Salvador Trade Register | Not supported | CNR Registro de Comercio: HTML/paid consultation only; no API. |
| Equatorial Guinea | Ministry of Commerce, Commercial Registry | Not supported | Commercial registry is paper-based; no online register. |
| Eritrea | Ministry of Trade and Industry, Commercial Registry | Not supported | No online commercial register. |
| Estonia | Centre of Registers and Information Systems - Registrite ja Infosüsteemide Keskus | Sample: [e-Business Register](https://documentation.cluedin.net/govern/rest-api-enricher-samples/e-business-register-estonia.md) |  |
| Ethiopia | Ministry of Trade and Industry | Not supported | MoTRI eTrade portal (etrade.gov.et) offers HTML licence lookup only; no documented API. |
| Fiji | Companies Registry | Not supported | Registrar of Companies (FCRO) online search is HTML/paid; no public API. |
| Finland | Finnish Business Information System | Sample: [YTJ](https://documentation.cluedin.net/govern/rest-api-enricher-samples/ytj-finland.md) |  |
| Florida (US) | Florida Department of Corporations | Not supported | Sunbiz HTML search; bulk data files via SFTP only; no per-company API. |
| France | Institut National de la Statistique et des Études Économiques (INSEE) | Sample: [Recherche d'entreprises](https://documentation.cluedin.net/govern/rest-api-enricher-samples/recherche-entreprises-france.md) |  |
| Fujairah (UAE) | Fujairah Chamber of Commerce & Industry- Online Directory | Not supported | No official per-company API found for this emirate's register: chamber directories and the economic department licence lookups are HTML-only portals; the federal National Economic Register (ner.economy.ae) is also web-only. (Only Dubai DED publishes licence/commerce-registry data via Dubai Pulse API.). |
| Fujian (China) | Fujian Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Gabon | Investment Promotion Agency - Commercial Register | Not supported | ANPI-Gabon/RCCM: no online queryable register API. |
| Gambia | iCommerce Registry | Not supported | ICommerce/MOJ registry is an HTML portal; no public API. |
| Gansu (China) | Gansu Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Georgia | National Agency of Public Registry, Ministry of Justice of Georgia | Not supported | NAPR (napr.gov.ge / enreg.reestri.gov.ge) offers only HTML search and extracts; no public API. |
| Georgia (US) | Georgia Secretary of State Corporations Division | Not supported | ECorp HTML search; bulk data purchase only; no API. |
| Germany | Common Register Portal | Not supported | Handelsregister.de/unternehmensregister.de remain session-bound HTML portals with no official API; only commercial scrapers/aggregators offer APIs. |
| Ghana | Ministry of Justice and Attorney General, Registrar General's Department | Not supported | ORC (formerly RGD) online search is HTML; no public API. |
| Greece | Greece General Electronic Commercial Registry | Sample: [GEMI](https://documentation.cluedin.net/govern/rest-api-enricher-samples/gemi-greece.md) |  |
| Grenada | Supreme Court Registry | Not supported | CAIPO Grenada / Supreme Court registry: HTML search at best; no API. |
| Guangdong (China) | Guangdong Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Guangxi (China) | Guangxi Zhuang Autonomous Region AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Guatemala | Registro Mercantil General de la Republica | Not supported | Registro Mercantil online consultation is HTML (and paid certificates); no public API. |
| Guinea | Trade and Personal Property Credit Register | Not supported | APIP/RCCM: no online queryable register API. |
| Guinea-Bissau | Center for the Formalization of Enterprises - Company Register | Not supported | CFE register not online as an API. |
| Guizhou (China) | Guizhou Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Guyana | Ministry of Legal Affairs, Deeds Registry | Not supported | Deeds and Commercial Registry search is HTML/in person; no API. |
| Hainan (China) | Hainan Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Haiti | Ministry of Commerce and Industry - Electronic Commerce Registry | Not supported | MCI electronic registry is HTML; no API. |
| Hawaii (US) | Hawai‘i Business Express (HBE), Hawai`i Information Consortium, LLC | Not supported | HBE / new BREG portal HTML search; only an out-of-date static export on data.honolulu.gov; no official API. |
| Hebei (China) | Hebei Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Heilongjiang (China) | Heilongjiang Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Henan (China) | Henan Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Honduras | Registro Mercantil | Not supported | Registro Mercantil run by chambers of commerce (HTML/paid); no public API. |
| Hong Kong | ICRIS CSC Companies Registry | Sample: [Companies Registry](https://documentation.cluedin.net/govern/rest-api-enricher-samples/companies-registry-hong-kong.md) |  |
| Hubei (China) | Hubei Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Hunan (China) | Hunan Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Hungary | Company Information and Electronic Company Registration Service, Ministry of Justice | Not supported | E-cegjegyzek.hu is an HTML search (free basic data); fuller data via paid services/resellers; no official public API found. |
| Iceland | Directorate of Internal Revenue - Company Directory | Not supported | Skatturinn Fyrirtaekjaskra offers HTML lookups by kennitala only; terms prohibit automated reuse; no public API documented (bulk requests by email). |
| Idaho (US) | Business Services, Secretary of State | Not supported | SOSbiz HTML search only; no API. |
| Illinois (US) | Business Services, Office of the Secretary of State | Not supported | HTML corporation/LLC search; paid bulk data subscription only; no API. |
| India | Ministry of Corporate Affairs - Company/LLP Master Data | Sample: [MCA](https://documentation.cluedin.net/govern/rest-api-enricher-samples/mca-india.md) |  |
| Indiana (US) | Business Services Division, Secretary of State | Not supported | INBiz HTML search; bulk data via subscription only; no documented API. |
| Indonesia | Ministry of Law and Human Rights - Company Information | Not supported | AHU Online (Ministry of Law) company data is paid and HTML/partner-only; no public API. |
| Inner Mongolia (China) | Inner Mongolia Autonomous Region AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Iowa (US) | Business Services Division, Secretary of State | Not supported | Former Socrata dataset ez5t-3qay retired; Iowa Data Hub now offers only bulk download (idh-be.iowa.gov/api/v1/datasets/554/rows.json is a zipped full dump); per-record /query/ endpoint returns 403 'Authentication credentials were not provided' with no public access process documented. |
| Iran | Legal Entities' National ID Portal | Not supported | Ilenc.ir national ID portal is captcha-protected HTML; no public API (and sanctions considerations). |
| Iraq | Ministry of Trade - Iraq Registrar of Companies | Not supported | Ministry of Trade registrar has no online queryable register API. |
| Ireland | Companies Registration Office, Department of Jobs, Enterprise and Innovation | Sample: [CRO](https://documentation.cluedin.net/govern/rest-api-enricher-samples/cro-ireland.md) |  |
| Israel | Israeli Corporations Authority, Department of Justice | Sample: [Companies Registrar](https://documentation.cluedin.net/govern/rest-api-enricher-samples/companies-registrar-israel.md) |  |
| Italy | Italian Business Register, Italian Chambers of Commerce | Not supported | InfoCamere's official 'Accesso alle banche dati' web service exists but is XML (sample EsempioTAGRicercaAnagrafica.xml) and paid by contract; no JSON API. |
| Jamaica | Companies Office of Jamaica | Not supported | COJ online search (ORB/eFiling) is HTML; no public API. |
| Japan | National Tax Agency | Sample: [gBizINFO](https://documentation.cluedin.net/govern/rest-api-enricher-samples/gbizinfo-japan.md) | The National Tax Agency's own corporate number API returns only CSV or XML; gBizINFO serves the same corporate numbers as JSON. |
| Jiangsu (China) | Jiangsu Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Jiangxi (China) | Jiangxi Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Jilin (China) | Jilin Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Jordan | Companies Control Department | Not supported | Companies Control Department search (ccd.gov.jo) is HTML; no public API. |
| Kansas (US) | Business Center | Not supported | KanAccess business entity search is HTML; bulk data only; no API. |
| Kazakhstan | Ministry of Justice - Database of legal entities | Sample: [data.egov.kz](https://documentation.cluedin.net/govern/rest-api-enricher-samples/egov-kazakhstan.md) | Official open-data portal copy of the Ministry of Justice register. |
| Kentucky (US) | Business Services, Office of the Secretary of State | Not supported | HTML business search; bulk downloads only; no API. |
| Kenya | Attorney General - Registrar of Companies | Not supported | BRS search is via eCitizen (login + fee); any API is for vetted partners only. |
| Kiribati | Ministry of Commerce, Industry and Cooperatives | Not supported | No online company register API. |
| Korea, Republic of | Land and building registry | Sample: [OpenDART](https://documentation.cluedin.net/govern/rest-api-enricher-samples/opendart-south-korea.md) |  |
| Kosovo | Kosovo Business Registration Agency | Not supported | ARBK (arbk.rks-gov.net) offers only HTML search; no public API. |
| Kuwait | Kuwait Chamber of Commerce & Industry | Not supported | KCCI/MOCI lookups are HTML/app based; no public API. |
| Kyrgyzstan | Ministry of Justice - Register of Legal Entities | Not supported | Ministry of Justice register (register.minjust.gov.kg) is an HTML search; no documented API. |
| Lao People's Democratic Republic | Ministry of Industry and Commerce, Enterprise Registry Office | Not supported | Enterprise Registry Office online search is HTML; no API. |
| Latvia | Register of Enterprises | Sample: [Enterprise Register](https://documentation.cluedin.net/govern/rest-api-enricher-samples/enterprise-register-latvia.md) |  |
| Lebanon | Ministry of Justice, Commercial Register | Not supported | Commercial register (cr.justice.gov.lb) is HTML search; no API. |
| Lesotho | Ministry of Trade, Registrar of Companies | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Liaoning (China) | Liaoning Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Liberia | Liberia Business Registry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Lithuania | Register of Legal Entities, State Enterprise Centre of Registers | Not supported | The open-data API blocks requests from cloud (Azure) IP addresses, so it could not be verified. |
| Louisiana (US) | Corporations Section, Office of the Secretary of State | Not supported | GeauxBIZ / Commercial Search HTML (paid subscription for details); no API. |
| Luxembourg | Registry of Trade and Companies | Not supported | LBR RCS search is free HTML; no public LBR API documentation (only reported enterprise/paid arrangements); no RCS dataset/API on data.public.lu. |
| Macau (China) | Services Bureau of Justice Affairs - Commercial Register | Not supported | DSAJ Commercial Register (Conservatória do Registo Comercial) offers paid online certificate requests/search only; no public API. |
| Macedonia | The Central Register of Macedonia | Not supported | CRRNM (crm.com.mk) provides HTML search and paid e-services; no public API. |
| Maine (US) | Division of Corporations, UCC and Commissions, Bureau of Corporations, Elections & Commissions, Department of the Secretary of State | Not supported | HTML corporate name search only; no API. |
| Malawi | Ministry of Justice | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Malaysia | Companies Commission of Malaysia | Not supported | SSM provides data only via appointed providers (SSM e-Info, MyDATA-SSM); their 'Corporate Integration Data' API is enquiry-only with no public docs/pricing - effectively closed-reseller access. |
| Maldives | Ministry of Economic Development | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Mali | The Investment Promotion Agency of Mali, Trade and Property Credit Register (RCCM) | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Malta | Registry of Companies, Malta Financial Services Authority | Sample: [MBR](https://documentation.cluedin.net/govern/rest-api-enricher-samples/mbr-malta.md) |  |
| Manitoba (Canada) | Companies Office, Department of Entrepreneurship, Training and Trade | Not supported | Companies Office paid HTML search; no API. |
| Marshall Islands | Marshall Islands Maritime & Corporate Administrators - International Registries, Inc. Entity Search | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Maryland (US) | Maryland Department of Assessments and Taxation | Not supported | SDAT Maryland Business Express HTML search; opendata.maryland.gov only publishes aggregate counts; no API. |
| Massachusetts (US) | Corporations Division, Secretary of the Commonwealth's Office | Not supported | Corporations Division HTML search only; no API. |
| Mauritania | Commercial Registry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Mauritius | Ministry of Finance and Economic Development, Companies Division - Companies and Businesses Registration Integrated System | Sample: [CBRIS](https://documentation.cluedin.net/govern/rest-api-enricher-samples/cbris-mauritius.md) |  |
| Mexico | Business Information System of Mexico. Ministry of the Economy | Sample: [DENUE](https://documentation.cluedin.net/govern/rest-api-enricher-samples/denue-mexico.md) |  |
| Michigan (US) | Corporations Division, Department of Licensing and Regulatory Affairs | Not supported | LARA Corporations Online Filing System HTML search; bulk data on request; no API (nothing on data.michigan.gov). |
| Micronesia, Federated States of | Registrar of Corporations | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Minnesota (US) | Office of the Minnesota Secretary of State Business & Lien system | Not supported | MBLS HTML search; bulk data purchase only; no API. |
| Mississippi (US) | Business Services, Office of the Secretary of State | Not supported | HTML business search; bulk data purchase only; no API. |
| Missouri (US) | Missouri Secretary of State - RegSys | Not supported | BizFile/RegSys HTML search; bulk data purchase only; no API (data.mo.gov has no corporate register dataset). |
| Moldova | Public Services Agency | Not supported | Register published only as monthly bulk XLSX on dataset.gov.md (CKAN, no datastore-active resources); no per-company API. |
| Mongolia | Mongolian State Registry Agency | Sample: [State Registration](https://documentation.cluedin.net/govern/rest-api-enricher-samples/burtgel-mongolia.md) |  |
| Montana (US) | Montana Secretary of State | Not supported | Biz.sosmt.gov HTML search only; no API. |
| Montenegro | Central Register of Business Entities | Not supported | CRPS (crps.me / eprijava.tax.gov.me) HTML search only; no public API. |
| Morocco | Central Trade Registry (OMPIC) | Not supported | OMPIC (directinfo.ma / directe.ompic.ma) web search and paid extracts only; no official public API found (only aggregators/scrapers). |
| Mozambique | Mozambique Commercial Registry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Myanmar | Directorate of Investment and Company Administration - Company Department | Not supported | DICA MyCO portal (myco.dica.gov.mm) search is web-only; no public API. |
| Namibia | Ministry of Trade and Industry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Nebraska (US) | Business Services, Secretary of State | Not supported | HTML corporate search (Nebraska.gov subscriber services); no documented API. |
| Nepal | Ministry of Industry - Office of the Company Registrar | Not supported | OCR company search (application.ocr.gov.np) is web-only; no public API. |
| Netherlands | Kamer van Koophandel (KvK) | Sample: [KVK](https://documentation.cluedin.net/govern/rest-api-enricher-samples/kvk-netherlands.md) |  |
| Nevada (US) | Nevada Secretary of State | Not supported | SilverFlume / Nevada business search HTML with bot protection; no API. |
| New Brunswick (Canada) | Corporate Registry | Not supported | SNB Corporate Registry HTML search only; no API. |
| New Hampshire (US) | Corporation Division, Secretary of State's Office | Not supported | QuickStart HTML business search only; no API. |
| New Jersey (US) | Business Records Service, Division of Revenue & Enterprise Services | Not supported | Business Records Service HTML (paid reports); no API; no register dataset on data.nj.gov. |
| New Mexico (US) | Office of the Secretary of State, Business Services Division | Not supported | HTML business search only; no API. |
| New York (US) | Corporation and Business Entity Database, Division of Corporations, State Records and UCC, Department of State | Sample: [New York Department of State](https://documentation.cluedin.net/govern/rest-api-enricher-samples/dos-new-york.md) |  |
| New Zealand | New Zealand Companies Office | Sample: [NZBN](https://documentation.cluedin.net/govern/rest-api-enricher-samples/nzbn-new-zealand.md) |  |
| Newfoundland and Labrador (Canada) | Registry of Companies, Department of Government Services | Not supported | CADO HTML registry search only; no API. |
| Nicaragua | Ministry of Development, Industry and Commerce | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Niger | National Institute of Statistics - Directory of Companies | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Nigeria | Corporate Affairs Commission | Sample: [CAC](https://documentation.cluedin.net/govern/rest-api-enricher-samples/cac-nigeria.md) |  |
| Ningxia (China) | Ningxia Hui Autonomous Region AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| North Carolina (US) | Corporations Division, Department of the Secretary of State | Not supported | HTML business entity search; bulk download only; no API. |
| North Dakota (US) | North Dakota Secretary of State - FirstStop | Not supported | FirstStop HTML search only; no API. |
| Northwest Territories (Canada) | Corporate Registries Online System (CROS), Department of Justice | Not supported | CROS HTML search only; no API. |
| Norway | Entity Registry, Brønnøysund Register Centre | Sample: [Brønnøysund](https://documentation.cluedin.net/govern/rest-api-enricher-samples/brreg-norway.md) |  |
| Nova Scotia (Canada) | Nova Scotia Registry of Joint Stock Companies | Not supported | Registry of Joint Stock Companies HTML search; data.novascotia.ca only has co-ops/condo datasets; no API. |
| Nunavut (Canada) | Department of Justice - Corporate Registries | Not supported | Corporate Registries online HTML search only; no API. |
| Ohio (US) | Corporation Database, Ohio Secretary of State | Not supported | Ohio SOS business search HTML (internal JSON backend undocumented); bulk reports only; no public API. |
| Oklahoma (US) | Business Filing Department, Oklahoma Secretary of State | Not supported | HTML corporation search; paid bulk records; no API. |
| Oman | Ministry of Commerce and Industry | Not supported | MOCIIP Invest Easy (business.gov.om) CR search is web-only/captcha; no public API. |
| Ontario (Canada) | Ontario Registry | Not supported | Ontario Business Registry HTML search and paid search products; programmatic access only via Partner Portal / authorized intermediaries (closed); no public API. |
| Oregon (US) | Corporation Division, Oregon Secretary of State | Sample: [Oregon Secretary of State](https://documentation.cluedin.net/govern/rest-api-enricher-samples/sos-oregon.md) |  |
| Pakistan | Securities and Exchange Commission of Pakistan | Not supported | SECP company name search (eservices.secp.gov.pk) is an HTML web form; no public API. |
| Palau | Office of the Attorney General - Corporate Registrar | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Panama | Public Registry of Panama | Not supported | Registro Público de Panamá online search is web-only (with paid certificates); no public API. |
| Papua New Guinea | Investment Promotion Authority - Companies Office - National Registry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Paraguay | Ministry of Justice | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Pennsylvania (US) | Pennsylvania Department of State | Sample: [Pennsylvania Department of State](https://documentation.cluedin.net/govern/rest-api-enricher-samples/dos-pennsylvania.md) |  |
| Peru | National Superintendency of Public Registries (SUNARP) | Not supported | SUNARP consultation services are web/captcha or paid (SPRL); interoperable services only for government via PIDE; no public company API. |
| Philippines | Philippines Business Registry | Sample: [SEC](https://documentation.cluedin.net/govern/rest-api-enricher-samples/sec-philippines.md) |  |
| Poland | Polish National Court Register | Sample: [KRS](https://documentation.cluedin.net/govern/rest-api-enricher-samples/krs-poland.md) |  |
| Portugal | Portal da Empresa | Not supported | Certidao Permanente is a paid access-code HTML service; no public company API. |
| Prince Edward Island (Canada) | Prince Edward Island Corporate/Business Names Registry | Not supported | Corporate/Business Names Registry HTML search (internal BusinessAPI endpoint undocumented); no official API. |
| Puerto Rico | PR Department of State - Register of Corporations and Institutions | Not supported | Rcp.estado.pr.gov HTML portal only; no documented official API (only commercial intermediaries). |
| Qatar | Qatar Chamber of Commerce and Industry - Business Directory | Not supported | Qatar Chamber directory and MoCI Qatar Business Map are web portals; no official open-data CR dataset/API found. |
| Qinghai (China) | Qinghai Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Quebec (Canada) | Quebec Registraire des entreprises | Not supported | Registraire des entreprises offers HTML search on Quebec.ca and a bulk ZIP open-data file (CC BY-NC-SA) on Donnees Quebec; no per-company API. |
| Ras Al-khaimah (UAE) | Ras al-Khaimah Chamber of Commerce and Industry | Not supported | No official per-company API found for this emirate's register: chamber directories and the economic department licence lookups are HTML-only portals; the federal National Economic Register (ner.economy.ae) is also web-only. (Only Dubai DED publishes licence/commerce-registry data via Dubai Pulse API.). |
| Rhode Island (US) | Division Of Business Services, Rhode Island Office of the Secretary of State | Not supported | Business.sos.ri.gov HTML search; bulk data only; no API. |
| Romania | National Trade Register Office, Ministry of Justice | Sample: [ANAF](https://documentation.cluedin.net/govern/rest-api-enricher-samples/anaf-romania.md) | Tax agency (ANAF) register, includes the trade register number; ONRC has no free API. |
| Russia | Unified State Register of Legal Entities | Not supported | FNS egrul.nalog.ru is a token/captcha-protected web form (its JSON calls are undocumented); official machine access is via SMEV (government only); open data is bulk. Sanctions: Russian state services subject to EU/UK/US sanctions - not recommended regardless. |
| Rwanda | Office of the Registrar General: Information services | Not supported | RDB online business registration/search is web-only; no public API. |
| Samoa | Samoa Companies Registry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| San Marino | Registry of Companies | Not supported | Registro delle Societa (Ufficio Attivita Economiche) offers no online public API; HTML/paper extracts only. |
| Saskatchewan (Canada) | Saskatchewan Corporate Registry, Information Services Corporation | Not supported | ISC Corporate Registry paid HTML search; no API. |
| Saudi Arabia | Ministry of Commerce and Industry - Commercial Register | Sample: [Wathq](https://documentation.cluedin.net/govern/rest-api-enricher-samples/wathq-saudi-arabia.md) |  |
| Senegal | Department of Justice, Commercial Registry (RCCM) | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Serbia | Serbian Business Registrations Agency | Sample: [APR](https://documentation.cluedin.net/govern/rest-api-enricher-samples/apr-serbia.md) |  |
| Seychelles | Seychelles Business Register | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Shaanxi (China) | Shaanxi Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Shandong (China) | Shandong Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Shanghai (China) | Shanghai Municipal AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Shanxi (China) | Shanxi Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Sharjah (UAE) | Sharjah Chamber of Commerce and Industry- Business Directory | Not supported | No official per-company API found for this emirate's register: chamber directories and the economic department licence lookups are HTML-only portals; the federal National Economic Register (ner.economy.ae) is also web-only. (Only Dubai DED publishes licence/commerce-registry data via Dubai Pulse API.). |
| Sichuan (China) | Sichuan Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Sierra Leone | Office of the Administrator and Registrar General | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Singapore | Directory of Registered Entities | Sample: [ACRA](https://documentation.cluedin.net/govern/rest-api-enricher-samples/acra-singapore.md) |  |
| Slovakia | Business Register, Ministry of Justice | Sample: [RPO](https://documentation.cluedin.net/govern/rest-api-enricher-samples/rpo-slovakia.md) |  |
| Slovenia | ePRS Slovenian Business Register | Sample: [AJPES](https://documentation.cluedin.net/govern/rest-api-enricher-samples/ajpes-slovenia.md) |  |
| Solomon Islands | Company Haus of Solomon Islands | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| South Africa | South Africa Companies and Intellectual Property Commission | Sample: [CIPC](https://documentation.cluedin.net/govern/rest-api-enricher-samples/cipc-south-africa.md) |  |
| South Carolina (US) | Business Filings database, South Carolina Secretary of State | Not supported | HTML business filings search only; no API. |
| South Dakota (US) | South Dakota Secretary of State | Not supported | Sosenterprise.sd.gov HTML search only; no API. |
| South Sudan | Ministry of Justice - Business Registry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Spain | Spanish Mercantile Registry | Not supported | Registradores (registradores.org) sells extracts via paid HTML/contract services; BORME open data is XML daily bulletins only; no JSON company API. |
| Sri Lanka | Department of Registrar the of Companies | Not supported | EROC (eroc.drc.gov.lk) name search is web-only; no public API. |
| Saint Kitts and Nevis | Financial Services Regulatory Commission, Registrar of Companies | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Saint Lucia | Registry of Companies & Intellectual Property (ROCIP) | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Saint Vincent and the Grenadines | Commerce and Intellectual Property Office, Commercial Registry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Sudan | Ministry of Justice, Commercial Registrations Department | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Suriname | Chamber of Commerce and Industry - Business Directory | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Swaziland | Swaziland Investment Promotion Authority, Registrar of Companies | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Sweden | Swedish Companies Registration Office | Sample: [Bolagsverket](https://documentation.cluedin.net/govern/rest-api-enricher-samples/bolagsverket-sweden.md) |  |
| Switzerland | Central Business Names Index | Sample: [Zefix](https://documentation.cluedin.net/govern/rest-api-enricher-samples/zefix-switzerland.md) |  |
| Syrian Arab Republic | Directorate of Finance, Commercial Register | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Sao Tome and Principe | Ministry of Justice, Guiché Único Empresas | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Taiwan, Province of China | Ministry of Economic Affairs, R.O.C - Commerce Industrial Services Portal | Sample: [MOEA](https://documentation.cluedin.net/govern/rest-api-enricher-samples/moea-taiwan.md) |  |
| Tajikistan | Tajikistan State Register of Legal Entities and Individual Entrepreneurs | Not supported | Tax Committee register lookup (andoz.tj) is HTML-only; no public API. |
| Tanzania | Business Registrations and Licensing Agency (BRELA) | Not supported | BRELA ORS (ors.brela.go.tz) search is web-only/login; no public API. |
| Tennessee (US) | Business Entity Database | Not supported | TNBear HTML business search; bulk data download only; no API. |
| Texas (US) | Texas Comptroller of Public Accounts | Sample: [Texas Comptroller](https://documentation.cluedin.net/govern/rest-api-enricher-samples/comptroller-texas.md) | Comptroller franchise-tax register; the Secretary of State has no API. |
| Thailand | Thailand Department of Business Development | Sample: [DBD](https://documentation.cluedin.net/govern/rest-api-enricher-samples/dbd-thailand.md) |  |
| Tianjin (China) | Tianjin Municipal AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Tibet (China) | Tibet Autonomous Region AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Timor-Leste | Ministry of Justice, Commercial Registry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Togo | Trade and Personal Property Credit Register (RCCM) | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Tonga | Kingdom of Tonga - Companies Office | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Trinidad and Tobago | Companies Registry, Ministry of Legal Affairs | Not supported | Companies Registry online search (rgd.legalaffairs.gov.tt) is web/paid only; no public API. |
| Tunisia | Tunisian Commercial Register | Not supported | RNE (registre-entreprises.tn) is a web portal with paid extracts; no official public API (only commercial aggregators such as Topograph/KYC). |
| Turkey | Central Registry Number System (MERSIS), Ministry of Customs and Trade | Not supported | MERSIS and Ticaret Sicili Gazetesi are e-Devlet/HTML services; no public company API. |
| Uganda | Uganda Registration Service Bureau (URSB) | Not supported | URSB OBRS (obrs.ursb.go.ug) name search is web-only; no published developer API (namecheck.ug claims URSB access but no public access process). |
| Ukraine | Ministry of Justice of Ukraine | Not supported | The official API EDR needs a paid NAIS contract, and its host did not answer our checks. |
| Umm Al-quwain (UAE) | Umm al-Quwain Chamber of Commerce and Industry | Not supported | No official per-company API found for this emirate's register: chamber directories and the economic department licence lookups are HTML-only portals; the federal National Economic Register (ner.economy.ae) is also web-only. (Only Dubai DED publishes licence/commerce-registry data via Dubai Pulse API.). |
| United Kingdom | UK Companies House | Enricher: [Companies House](https://documentation.cluedin.net/govern/enrichment/companies-house.md) |  |
| Uruguay | Uruguay General Directorate of Registers | Not supported | DGR consultations are web/paid in person; no public API for company register data. |
| Utah (US) | Utah Division of Corporations & Commercial Code, Department of Commerce | Not supported | OneStop/corporations.utah.gov HTML search; paid Business Entity List bulk service; no API. |
| Uzbekistan | State Register of Legal Entities | Not supported | Statistics Agency/Ministry of Justice offer free web lookups by STIR only; data.egov.uz open-data API serves bulk datasets (keyed via OneID), not per-company register lookups; no documented register API. |
| Vanuatu | Vanuatu Financial Services Commission | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Venezuela | Single Register of Tax Information | Not supported | SENIAT RIF lookup is a captcha-protected web form; no public API. |
| Vermont (US) | Corporations Division, Vermont Secretary of State | Not supported | Bizfilings.vermont.gov HTML search only; no register dataset on data.vermont.gov; no API. |
| Viet Nam | Ministry of Planning and Investment - Department of Business Registration - Company Register | Not supported | National Business Registration Portal (dangkykinhdoanh.gov.vn) search is captcha-protected HTML; no public API. |
| Virginia (US) | State Corporation Commission | Not supported | SCC Clerk's Information System HTML search; free bulk data download files only; no per-company API. |
| Washington (US) | Corporations Division, Office of the Secretary of State | Not supported | CCFS HTML search (internal endpoints undocumented); bulk data downloads only; nothing on data.wa.gov; no API. |
| Palestinian Territory | Ministry of National Economy, Companies Registration Department, Companies Registry | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| West Virginia (US) | West Virginia Secretary of State | Not supported | HTML business organization search; bulk data only; no API. |
| Wisconsin (US) | Corporation Section, Division of Corporate & Consumer Services, Department of Financial Institutions | Not supported | DFI corporate records HTML search only; no API. |
| Wyoming (US) | Business Division, Wyoming Secretary of State | Not supported | Wyobiz HTML search; free bulk CSV download only; no per-company API. |
| Xinjiang (China) | Xinjiang Uyghur Autonomous Region AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Yemen | Ministry of Industry and Trade - Commercial Register | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Yukon (Canada) | Corporate Affairs, Department of Community Services | Not supported | YCOR HTML search only; no API. |
| Yunnan (China) | Yunnan Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Zambia | Patent And Companies Registration Agency (PACRA) | Not supported | PACRA public search (search.pacra.org.zm) is web-only; integration only via data-sharing agreements by email request. |
| Zhejiang (China) | Zhejiang Provincial AIC Enterprise Registry | Not supported | China's National Enterprise Credit Information Publicity System (gsxt.gov.cn, SAMR), which replaced the provincial AIC registries, is a captcha- and (since 2021) real-name-login-protected web portal with no official public API; programmatic access exists only via commercial aggregators (Qichacha, Tianyancha etc.). |
| Zimbabwe | Department of Deeds Companies & Intellecetual Property - Registrar of Companies | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Greenland | The Greenlandic Business Register | Enricher: [CVR](https://documentation.cluedin.net/govern/enrichment/cvr.md) |  |
| Aruba | Aruba Chamber of Commerce Registry | Not supported | Aruba Chamber of Commerce trade registry search is web-only/paid extracts; no public API. |
| Gibraltar | Companies House Gibraltar | Not supported | Companies House Gibraltar offers an HTML/paid online search only; no public API. |
| Isle of Man | Isle of Man Companies Registry | Not supported | Services.gov.im company search is HTML only; no public API. |
| Jersey | JFSC Companies Registry | Not supported | JFSC Registry API exists but is SOAP with API key + client signing certificate and restricted to trust companies/regulated service providers; public search is HTML. |
| Liechtenstein | Commercial Register Liechtenstein | Not supported | Amt fur Justiz Handelsregister (oera.li) offers HTML search and fee-based extracts; no official API found. |
| Cuba | National Office of Statistics & Information (ONEI) | Not supported | No official API: register is available only via an HTML search portal, paid extracts or in-person/paper records; nothing programmatic published by the registrar. |
| Guernsey | Guernsey Registry | Not supported | Guernseyregistry.com search is HTML only; no public API. |
| Curaçao | Curaçao Chamber of Commerce & Industry | Not supported | Curaçao Chamber of Commerce register search is HTML-only; terms prohibit automated harvesting; no public API. |
| French Guiana | Institut National de la Statistique et des Études Économiques (INSEE) | Sample: [Recherche d'entreprises](https://documentation.cluedin.net/govern/rest-api-enricher-samples/recherche-entreprises-france.md) |  |
| Guadeloupe | Institut National de la Statistique et des Études Économiques (INSEE) | Sample: [Recherche d'entreprises](https://documentation.cluedin.net/govern/rest-api-enricher-samples/recherche-entreprises-france.md) |  |
| Martinique | Institut National de la Statistique et des Études Économiques (INSEE) | Sample: [Recherche d'entreprises](https://documentation.cluedin.net/govern/rest-api-enricher-samples/recherche-entreprises-france.md) |  |
| Mayotte | Institut National de la Statistique et des Études Économiques (INSEE) | Sample: [Recherche d'entreprises](https://documentation.cluedin.net/govern/rest-api-enricher-samples/recherche-entreprises-france.md) |  |
| Réunion | Institut National de la Statistique et des Études Économiques (INSEE) | Sample: [Recherche d'entreprises](https://documentation.cluedin.net/govern/rest-api-enricher-samples/recherche-entreprises-france.md) |  |
| Saint Barthélemy | Institut National de la Statistique et des Études Économiques (INSEE) | Sample: [Recherche d'entreprises](https://documentation.cluedin.net/govern/rest-api-enricher-samples/recherche-entreprises-france.md) |  |
| Saint Martin (French part) | Institut National de la Statistique et des Études Économiques (INSEE) | Sample: [Recherche d'entreprises](https://documentation.cluedin.net/govern/rest-api-enricher-samples/recherche-entreprises-france.md) |  |
| Saint Pierre and Miquelon | Institut National de la Statistique et des Études Économiques (INSEE) | Sample: [Recherche d'entreprises](https://documentation.cluedin.net/govern/rest-api-enricher-samples/recherche-entreprises-france.md) |  |

Up: [REST API enricher samples](https://documentation.cluedin.net/govern/rest-api-enricher-samples.md)
