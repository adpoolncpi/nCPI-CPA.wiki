# 포스트백 메크로 (Postback Macro)
## 메크로 값 (List of Macro)
.
* Adv_sub1 - Adv_sub5 -> 트래킹 솔루션에서 받는 커스텀 메크로 (Custom Macro of App Analytics Tool's Data)
* aff_sub 귀사에 클릭 아이디 (your clickid macro to be passed on) - **> MANDATORY**
* aff_sub2-aff_sub5 귀사에 커스텀 메크로 (your custom parameter)
* 이벤트명은 이벤트 포스트백에 기입후 전달 예정 - we will fill in event_name for your eventpostback
* 인스톨, 이벤트 포스트백 구성하여 DMC미디어에게 전달 - send us your full install and event postback URL

**Macro Description**
*  `{offer_id}`    |     	ID of offer.
* `{offer_name}`	Name of offer.
* `{affiliate_id}`	ID of affiliate.
* `{affiliate_name}`	Company name of affiliate.
* `{aff_sub}`	YOUR CLICK ID
* `{aff_sub2}`	Affiliate sub ID 2 specified in the tracking link.
* `{aff_sub3}`	Affiliate sub ID 3 specified in the tracking link.
* `{aff_sub4}`	Affiliate sub ID 4 specified in the tracking link.
* `{aff_sub5}`	Affiliate sub ID 5 specified in the tracking link.
* `{advertiser_id}`	ID of advertiser.
* `{source}`	Affiliate traffic source specified in the tracking link.
* `{aid}`	Google adid or iOS ifa.
* `{session_ip}`IP address that started the tracking session.
* `{transaction_id}`	ID of the transaction for your network. Don't get confused with an ID an affiliate passes into aff_sub.
* `{fingerprint}`	information collected about a remote computing device for the purpose of identification.
* `{date}`	Current date of conversion formatted as YYYY-MM-DD.
* `{datetime}`	Current date and time of conversion formatted as YYYY-MM-DD HH:MM:SS.
* `{time}`	Current time of conversion formatted as HH:MM:SS.
* `{user_agent}`	browser user agent.
* `{city}`	City where the click came from.
* `{region_code}`	User's ISO two-letter region code provided by Digital Element based on IP address. For example, "NY" for New York stat.
* `{country_code}`	User's ISO two-letter country code provided by Digital Element based on IP address. For example, "US" for United States.
* `{device_brand}`	For mobile app tracking, the brand name of the mobile device (example: Apple).
* `{device_model}`	For mobile app tracking, the model of the mobile device (example: iPhone).
* `{device_os_version}`	For mobile app tracking, the numerical version of the device operating system (example: 4.3.2).
* `{device_os}`	For mobile app tracking, the operating system of the device (example: iOS).
* `{adv_sub}`	Advertiser sub specified in the conversion pixel / URL.
* `{adv_sub2}`	Install UNIX DATETIME (from App Analytics Tool)
* `{adv_sub3}`	Device Setting Region (from App Analytics Tool)
* `{adv_sub4}`	Device Mobile Carrier (from App Analytics Tool)
* `{adv_sub5}`	Click UNIX DATETIME (from App Analytics Tool)
* `{amount}`	amount generated for advertiser from conversion.
* `{google_aid}`	For mobile app tracking, the Google Android advertiser identifier used to attribute clicks to installs for apps in the Google Play store.
* `{ios_ifa}`	For mobile app tracking, Apple’s advertiser identifier with iOS 6+.
* `{windows_aid}`	Windows device advertising identifier.
* `{payout}`	Amount paid to affiliate for conversion.
* `{goal_id}`	ID of goal for offer.
* `{param}`	
* `{ip}`
* `{device_id}`	EMEI, only available for Android devices
* `{android_id}`	Raw Android ID or Windows Hardware ID
* `{mac_address}`	
* `{odin}`	
* `{user_id}`	Custom ID assigned to user by the app (used primarily for re-engagement campaigns)
* `{unid}`	Windows Advertising ID

**Postback Example**
http://tracking.ncpi.adpool.co.kr/aff_lsr?transaction_id={transaction_id}&google_aid={android-id}&ios_ifa={idfa}&ip={ip}&device_os_version={os-version}&adv_sub4={carrier}&device_model={device-model}&adv_sub={city}&adv_sub2={install-unix-ts}&adv_sub3={country-code}&adv_sub5={click-ts}&source={source}&aff_sub={aff_sub}

***
# 트래킹 링크 (Tracking Link)
## 예시 (Example)

**Tracking Link Example** 
http://tracking.ncpi.adpool.co.kr/aff_c?offer_id=0&aff_id=0&aff_sub={YOURCLICKID}&source={YOURSUBPUBID}

* aff_sub은 귀사에 클릭아이디 (aff_sub is your CLICKID)
* source은 귀사에 하위매체아이디 (source is your subpublisher ID)
* 메크로 추가 가능 (feel free to add any additional macros)