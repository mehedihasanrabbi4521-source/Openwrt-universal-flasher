# সব ইরোর ও সমাধান

[English](troubleshooting-en.md) · [সব রাউটার](README.md)

পেজে **Ctrl+F** চেপে ইরোরের লেখার একটি অংশ খুঁজুন। `…` মানে আলাদা আলাদা মান বসবে।

## আগে এগুলো দেখুন

| সমস্যা | সমাধান |
|---|---|
| ডাউনলোড ব্যর্থ / ইন্টারনেট সমস্যা | ইন্টারনেট ফিরলে আবার 'ডাউনলোড' চাপুন। IP fixed থাকলে আগে automatic করুন। |
| Checksum বা ফাইলের গঠন মেলেনি | ফাইল ব্যবহার করবেন না। মডেল/ভার্সন মিলিয়ে আবার ডাউনলোড করুন। |
| ভুল মডেল | থামুন। স্টিকার দেখে সঠিক মডেল বেছে নিন। জোর করবেন না। |
| Adapter দেখা যায় না / IP বদলায় না | কেবল লাগিয়ে রাউটার অন রাখুন; Windows অনুমতি চাইলে Yes। |
| TFTP চালু হয় না / রাউটার ফাইল চায় না | PC-র IP ও ফাইলের নাম মিলান, অন্য TFTP app বন্ধ করুন, Firewall-এ app Allow করুন, Reset-এর সময় আবার মেনে চেষ্টা করুন। |
| রাউটার পেজ খোলে না | ঠিকানা http:// দিয়ে লিখুন, অন্য ব্রাউজার বা private window ব্যবহার করুন। |
| স্টক পেজ ফাইল নেয় না (যেমন error 18005) | থামুন। অন্য ফাইল জোর করে দেবেন না; ভার্সন ও স্টক ফার্মওয়্যার মিলান। |
| OpenWrt সাড়া দেয় না | ৫ মিনিট অপেক্ষা, PC IP automatic, কেবল খুলে লাগান, http://192.168.1.1। তবু না হলে নিচের রিকভারি। |
| SSH: REMOTE HOST IDENTIFICATION HAS CHANGED | নিজে ফ্ল্যাশ করার পর হলে গাইড পেজে 'পুরনো SSH key মুছুন' চাপুন। |
| sysupgrade -T ব্যর্থ | ফাইলটি এই রাউটারের নয় বা নষ্ট। ফ্ল্যাশ করবেন না। |

## কানেক্ট না হলে

- কেবল LAN পোর্টে আছে কিনা দেখুন (WAN নয়); অন্য কেবল বা অন্য LAN পোর্ট ব্যবহার করুন।
- PC-র WiFi, VPN বন্ধ করুন। Win+R → ncpa.cpl-এ Ethernet চালু আছে কিনা দেখুন।
- 'অবস্থা পরীক্ষা' চাপুন: অ্যাপ নিজেই ধাপে লেখা IP-এর সংযোগ পরীক্ষা করে (CMD লাগবে না)।
- রাউটার বন্ধ করে ১০ সেকেন্ড পর চালু করুন, ২-৩ মিনিট অপেক্ষা করুন। (ফ্ল্যাশ চলাকালে কখনোই বন্ধ করবেন না।)

## ফ্ল্যাশ ও pre-flight পরীক্ষা

**করণীয়:** পরীক্ষা আটকালে কিছু লেখা হয়নি। কারণটি ঠিক করুন (সঠিক ফাইল ও মডেল, নতুন ব্যাকআপ, তারযুক্ত স্থির সংযোগ, RAM কম হলে রাউটার reboot), তারপর আবার করুন। জোর করবেন না।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| only root is supported | শুধু root ইউজার দিয়ে কাজ হবে |
| cannot read board info: … | রাউটারের board তথ্য পড়া যায়নি: … |
| cannot verify router free RAM (/proc/meminfo unavailable); nothing was flashed | রাউটারের খালি RAM যাচাই করা যায়নি; কিছু ফ্ল্যাশ হয়নি |
| cannot verify free space on /tmp (df -k /tmp unavailable); nothing was flashed | /tmp-এর খালি জায়গা যাচাই করা যায়নি; কিছু ফ্ল্যাশ হয়নি |
| insufficient free RAM (… MB free, need at least … MB); nothing was flashed | খালি RAM কম (… MB আছে, দরকার কমপক্ষে … MB); কিছু ফ্ল্যাশ হয়নি |
| insufficient space on /tmp (… MB free, need at least … MB); nothing was flashed | /tmp-এ জায়গা কম (… MB আছে, দরকার কমপক্ষে … MB); কিছু ফ্ল্যাশ হয়নি |
| backup belongs to profile '…', not '…' | ব্যাকআপটি '…' প্রোফাইলের, '…'-এর নয় |
| backup hardware revision '…' does not match '…' | ব্যাকআপের hardware revision '…' মেলে না '…'-এর সাথে |
| backup manifest has no board_name; cannot confirm it matches this router | ব্যাকআপে board_name নেই; এই রাউটারের কিনা নিশ্চিত করা যাচ্ছে না |
| backup board '…' does not match router board '…' | ব্যাকআপের board '…' রাউটারের board '…'-এর সাথে মেলে না |
| backup MAC address does not match this router | ব্যাকআপের MAC address এই রাউটারের সাথে মেলে না |
| upload failed: … | আপলোড ব্যর্থ: … |
| the uploaded file could not be verified on the router (sha256sum unavailable or failed); nothing was flashed | রাউটারে আপলোড হওয়া ফাইল যাচাই করা যায়নি; কিছু ফ্ল্যাশ হয়নি |
| the file on the router differs from the verified image (corrupted upload); nothing was flashed | রাউটারের ফাইল যাচাই করা image-এর সাথে মেলে না (আপলোড নষ্ট); কিছু ফ্ল্যাশ হয়নি |
| device rejected image: … | রাউটার image-টি গ্রহণ করেনি: … |
| sysupgrade failed to start: … | sysupgrade শুরু হয়নি: … |
| backup is missing critical partition '…' | ব্যাকআপে জরুরি partition '…' নেই |
| explicit confirmation is required | আপনার স্পষ্ট সম্মতি দরকার |
| only sysupgrade images may be used on an installed OpenWrt router | OpenWrt চালু রাউটারে শুধু sysupgrade image ব্যবহার করা যায় |
| Wi-Fi flashing requires Keep settings ON so wireless access returns after reboot | Wi-Fi দিয়ে ফ্ল্যাশ করতে Keep settings চালু রাখতে হবে, যাতে reboot-এর পর Wi-Fi ফিরে আসে |
| device board does not match the selected profile | রাউটারের board বাছাই করা প্রোফাইলের সাথে মেলে না |
| cancelled before flashing started | ফ্ল্যাশ শুরুর আগেই বাতিল করা হয়েছে |
| live router board '…' does not match expected '…' | রাউটারের board '…', কিন্তু হওয়ার কথা '…' |
| backup does not match this router: … | ব্যাকআপ এই রাউটারের সাথে মেলে না: … |
| could not re-read board from router before flashing: … | ফ্ল্যাশের আগে রাউটার থেকে board আবার পড়া যায়নি: … |
| router resource check failed: … | রাউটারের RAM/জায়গা পরীক্ষা ব্যর্থ: … |

## Serial ও RAM-boot রিকভারি

**করণীয়:** সঠিক device id ও revision দিন, এই মডেলের initramfs ফাইল নিন, TX/RX/GND (3.3 V, VCC নয়) ও baud rate দেখুন। board নাম না মিললে ফ্ল্যাশ করবেন না।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| the router did not report available RAM; nothing was flashed | রাউটার খালি RAM জানায়নি; কিছু ফ্ল্যাশ হয়নি |
| not enough free RAM (… MB for a … MB image); nothing was flashed | খালি RAM যথেষ্ট নয় (… MB, image … MB); কিছু ফ্ল্যাশ হয়নি |
| not enough space on /tmp; nothing was flashed | /tmp-এ যথেষ্ট জায়গা নেই; কিছু ফ্ল্যাশ হয়নি |
| the router did not confirm an identical copy (SHA-256); nothing was flashed | রাউটার হুবহু একই কপি নিশ্চিত করেনি (SHA-256); কিছু ফ্ল্যাশ হয়নি |
| the router rejected this image; nothing was flashed | রাউটার এই image গ্রহণ করেনি; কিছু ফ্ল্যাশ হয়নি |
| this image cannot keep settings; nothing was flashed | এই image-এ সেটিংস রাখা যায় না; কিছু ফ্ল্যাশ হয়নি |
| sysupgrade was refused: … | sysupgrade প্রত্যাখ্যান হয়েছে: … |
| enter the exact OpenWrt device id, for example tplink_archer-c7-v2 | সঠিক OpenWrt device id লিখুন, যেমন tplink_archer-c7-v2 |
| enter the hardware revision printed on the router label | রাউটারের লেবেলে লেখা hardware revision লিখুন |
| revision '…' does not match device id '…' | revision '…' device id '…'-এর সাথে মেলে না |
| image file not found | image ফাইল পাওয়া যায়নি |
| this is not an initramfs image for '…' (sysupgrade and factory images are refused) | এটি '…'-এর initramfs image নয় (sysupgrade ও factory image চলবে না) |
| not a uImage or FIT file; use the guided steps for this device | এটি uImage বা FIT ফাইল নয়; এই রাউটারের গাইড করা ধাপ অনুসরণ করুন |
| image is empty or larger than 64 MB | image ফাঁকা অথবা 64 MB-এর বড় |
| image (… MB) does not fit safely at 0x… in … MB RAM | image (… MB) 0x… ঠিকানায় … MB RAM-এ নিরাপদে আঁটবে না |
| command not allowed: … | এই command অনুমোদিত নয়: … |
| this bootloader is not a recognised U-Boot; use the guided steps | এই bootloader পরিচিত U-Boot নয়; গাইড করা ধাপ অনুসরণ করুন |
| unknown transfer method | অজানা transfer পদ্ধতি |
| bad address | ঠিকানাটি ভুল |
| booted system reports board '…', not '…'. Do NOT flash; power-cycle the router | চালু হওয়া সিস্টেমের board '…', '…' নয়। ফ্ল্যাশ করবেন না; রাউটার বন্ধ করে আবার চালু করুন |
| no expected answer on the serial console | serial console থেকে প্রত্যাশিত উত্তর আসেনি |
| RAM size unknown (no bdinfo); enter the router's RAM in MB | RAM-এর পরিমাণ জানা যায়নি; রাউটারের RAM কত MB তা লিখুন |
| TFTP transfer failed or size differs | TFTP transfer ব্যর্থ বা ফাইলের আকার মেলেনি |
| this U-Boot cannot verify the loaded data; not booting | এই U-Boot লোড হওয়া ডেটা যাচাই করতে পারে না; boot করা হচ্ছে না |
| data in RAM differs from the file; not booting | RAM-এর ডেটা ফাইলের সাথে মেলে না; boot করা হচ্ছে না |
| enter the exact device id and the hardware revision from the label | সঠিক device id ও লেবেলের hardware revision লিখুন |
| only the official squashfs-sysupgrade image for '…' can be written | শুধু '…'-এর official squashfs-sysupgrade image লেখা যাবে |
| this image type cannot be raw-written (NAND/tar images need sysupgrade) | এই ধরনের image সরাসরি লেখা যায় না (NAND/tar image-এ sysupgrade লাগে) |
| router command failed: … | রাউটারের command ব্যর্থ: … |

## সরাসরি partition লেখা

**করণীয়:** লেখার সময় mtd error বা সংযোগ কাটলে reboot বা বন্ধ করবেন না; ৫ মিনিট অপেক্ষা করে অফিসিয়াল পেজ দেখুন। অন্যথায় sysupgrade ও এই রাউটারেরই ব্যাকআপ ব্যবহার করুন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| router reports board '…', not '…' | রাউটারের board '…', '…' নয় |
| this router has no single 'firmware' partition; use sysupgrade instead | এই রাউটারে আলাদা 'firmware' partition নেই; sysupgrade ব্যবহার করুন |
| image is larger than the firmware partition | image firmware partition-এর চেয়ে বড় |
| no ART/factory partition found to prove the backup belongs to this router | ব্যাকআপটি এই রাউটারের কিনা প্রমাণের ART/factory partition পাওয়া যায়নি |
| uploaded file differs from the image | আপলোড হওয়া ফাইল image-এর সাথে মেলে না |
| mtd reported an error; do not reboot, retry or restore: … | mtd error দিয়েছে; reboot করবেন না, আবার চেষ্টা বা restore করুন: … |
| the router could not download the image (allow this program in the firewall) | রাউটার image ডাউনলোড করতে পারেনি (firewall-এ এই প্রোগ্রাম allow করুন) |
| telnet cannot make a backup; choose a complete backup folder of this router | telnet দিয়ে ব্যাকআপ হয় না; এই রাউটারের সম্পূর্ণ ব্যাকআপ ফোল্ডার বাছুন |
| backup of '…' is not from this router | '…'-এর ব্যাকআপ এই রাউটারের নয় |
| connection lost during the write: the result is unknown. Do not power off for 5 minutes | লেখার সময় সংযোগ কেটে গেছে: ফল অজানা। ৫ মিনিট রাউটার বন্ধ করবেন না |
| image is empty or larger than 128 MB | image ফাঁকা অথবা 128 MB-এর বড় |
| the computer and the router need different addresses | কম্পিউটার ও রাউটারের ঠিকানা আলাদা হতে হবে |

## nmrpflash ও TFTP

**করণীয়:** Npcap ইনস্টল করুন, সঠিক adapter বাছুন, রাউটার চালুর আগে app-এর বাটন চাপুন, Windows Firewall-এ Allow দিন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| choose the nmrpflash program first | আগে nmrpflash প্রোগ্রামটি বাছুন |
| cancelled; check the router before trying again | বাতিল হয়েছে; আবার চেষ্টার আগে রাউটার দেখে নিন |
| nmrpflash failed (…): … | nmrpflash ব্যর্থ (…): … |
| enter the interface name shown by 'List interfaces' (for example net0) | 'List interfaces'-এ দেখানো interface নাম লিখুন (যেমন net0) |
| no answer from the router (is its recovery TFTP server running?) | রাউটার থেকে সাড়া নেই (recovery TFTP server চালু আছে কি?) |
| cancelled; the router may hold an incomplete file | বাতিল হয়েছে; রাউটারে অসম্পূর্ণ ফাইল থাকতে পারে |

## SSH সংযোগ ও command

**করণীয়:** Windows OpenSSH Client ইনস্টল করুন, রাউটারে SSH চালু আছে কিনা, key-র path ও IP দেখুন; reboot-এর পর ১ মিনিট অপেক্ষা করে আবার করুন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| cannot load SSH key …: … | SSH key … লোড করা যায়নি: … |
| Key for …:… is not trusted. | …:…-এর key বিশ্বস্ত হিসেবে সেভ করা নেই। |
| empty ssh/scp command | ssh/scp command ফাঁকা |
| unsupported program for paramiko backend: … | paramiko দিয়ে এই প্রোগ্রাম চলে না: … |
| scp command missing source or destination | scp command-এ source বা destination নেই |
| scp destination missing remote path | scp destination-এ রাউটারের path নেই |
| paramiko_run_to_file only supports ssh | paramiko_run_to_file শুধু ssh চালায় |
| paramiko_run_cancellable only supports ssh | paramiko_run_cancellable শুধু ssh চালায় |
| ssh error: … | SSH ত্রুটি: … |
| ssh connect failed: … | SSH সংযোগ ব্যর্থ: … |
| ssh command missing target or remote command | ssh command-এ target বা command নেই |
| timeout after …s: … | … সেকেন্ডেও সাড়া আসেনি: … |
| ssh stream failed: … | SSH stream ব্যর্থ: … |
| ssh command failed: … | SSH command ব্যর্থ: … |

## রাউটার লগইন ও সেভ করা রাউটার

**করণীয়:** LAN-এর private ঠিকানা (যেমন 192.168.1.1) দিন, username/password দেখুন, VPN বন্ধ করুন। certificate বা fingerprint না মিললে নিজে ফ্ল্যাশ/রিসেট করলে তবেই এগোন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| only IPv4 LAN addresses are supported | শুধু IPv4 LAN ঠিকানা চলবে |
| response is not a `system board` result | উত্তরটি `system board`-এর ফল নয় |
| certificate fingerprint does not match the pinned value | certificate fingerprint সেভ করা মানের সাথে মেলে না |
| cannot read the certificate from …:… (…) | …:… থেকে certificate পড়া যায়নি (…) |
| port out of range | port নম্বর সীমার বাইরে |
| ubus error: … | ubus ত্রুটি: … |
| malformed ubus result | ubus-এর উত্তর ভাঙা |
| login failed | লগইন ব্যর্থ |
| cannot reach …:… (…) | …:…-এ পৌঁছানো যাচ্ছে না (…) |
| router did not return JSON-RPC (is this LuCI/uhttpd?) | রাউটার JSON-RPC উত্তর দেয়নি (এটা কি LuCI/uhttpd?) |
| host must be an IPv4 address or a host name | host হিসেবে IPv4 ঠিকানা বা host name দিন |
| is not a private LAN address; this application only talks to routers on your local network | এটি private LAN ঠিকানা নয়; এই app শুধু আপনার local network-এর রাউটারের সাথে কাজ করে |
| ssh_auth must be key or none | ssh_auth হতে হবে key বা none |
| tls_pin must be a SHA-256 fingerprint | tls_pin হতে হবে SHA-256 fingerprint |
| invalid user name | ইউজার নাম সঠিক নয় |
| group must be text of at most 40 characters | group সর্বোচ্চ ৪০ অক্ষরের হতে পারে |
| timeout must be 0 (default) or 2-120 seconds | timeout হতে হবে 0 (default) অথবা 2-120 সেকেন্ড |
| duplicate router id | একই router id দুবার আছে |
| a router with this name already exists | এই নামে একটি রাউটার আগেই আছে |
| unknown router | অজানা রাউটার |
| '…' did not resolve to an IPv4 address | '…' থেকে কোনো IPv4 ঠিকানা পাওয়া যায়নি |

## ব্যাকআপ ফাইল

**করণীয়:** সঠিক password (৮+ অক্ষর) ও এই app-এর অক্ষত ব্যাকআপ দিন। পুরনো ব্যাকআপ overwrite হয় না; নতুন নাম দিন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| not a router backup file | এটি রাউটার ব্যাকআপ ফাইল নয় |
| cannot change field: … | এই field বদলানো যায় না: … |
| '…' could not be resolved: … | '…'-এর ঠিকানা বের করা যায়নি: … |
| an empty password is not allowed | ফাঁকা পাসওয়ার্ড চলবে না |
| the backup password must be at least … characters | ব্যাকআপ পাসওয়ার্ড কমপক্ষে … অক্ষরের হতে হবে |
| not an encrypted backup file | এটি encrypted ব্যাকআপ ফাইল নয় |
| already exists; refusing to overwrite a backup file | ফাইলটি আগে থেকেই আছে; ব্যাকআপ ফাইল overwrite করা হবে না |
| archive is empty or exceeds the allowed size | archive ফাঁকা বা অনুমোদিত আকারের চেয়ে বড় |
| keep_last must be at least 1 | keep_last কমপক্ষে 1 হতে হবে |
| wrong password, or the file was modified or damaged | পাসওয়ার্ড ভুল, অথবা ফাইল বদলানো বা নষ্ট |
| this backup is encrypted; a password is required | ব্যাকআপটি encrypted; পাসওয়ার্ড দরকার |
| not a valid backup archive | সঠিক ব্যাকআপ archive নয় |
| unexpected folder in archive | archive-এ অপ্রত্যাশিত ফোল্ডার আছে |
| unsafe name in archive: … | archive-এ অনিরাপদ নাম: … |

## অ্যাপ আপডেট

**করণীয়:** নামানো ফাইল চালাবেন না। GitHub release পেজ থেকে নিজে নামিয়ে SHA256SUMS.txt মিলান।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| update repository not configured | update repository সেট করা নেই |
| the update manifest is malformed | update manifest-এর গঠন ভুল |
| update URL is not an official GitHub Release asset | update URL অফিসিয়াল GitHub Release-এর ফাইল নয় |
| bad sha256 | sha256 মানটি ভুল |
| signature check returned an unexpected result | signature পরীক্ষায় অপ্রত্যাশিত ফল এসেছে |
| signature check failed: … | signature পরীক্ষা ব্যর্থ: … |
| installer not trusted: … | installer বিশ্বস্ত নয়: … |
| the update manifest is not valid JSON | update manifest সঠিক JSON নয় |
| manifest missing … | manifest-এ … নেই |
| the update manifest has an invalid size or version | update manifest-এর size বা version ভুল |
| signature check returned unreadable output | signature পরীক্ষার ফল পড়া যায়নি |
| installer integrity: … | installer অক্ষত নেই: … |

## Flash chip dump পরীক্ষা

**করণীয়:** clip, তার ও power দেখুন, chip-এর আসল size দিন, দুটি আলাদা ফাইলে দুইবার পড়ুন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| enter the router model and hardware revision | রাউটারের model ও hardware revision লিখুন |
| enter the flash chip size in MB (1, 2, 4 ... 128), read from the chip's datasheet | chip-এর datasheet দেখে flash chip-এর আকার MB-তে লিখুন (1, 2, 4 ... 128) |
| choose at least two separate reads of the chip | chip থেকে আলাদা করে পড়া অন্তত দুটি ফাইল বাছুন |
| dump file not found | dump ফাইল পাওয়া যায়নি |
| the same file was chosen twice; read the chip again | একই ফাইল দুবার বাছা হয়েছে; chip আবার পড়ুন |
| every dump must be exactly … MB | প্রতিটি dump ঠিক … MB হতে হবে |
| the reads differ: check the clip, wiring and power, then read again | দুবারের পড়া মেলেনি: clip, তার ও power দেখে আবার পড়ুন |
| the dump is blank; the chip was not read | dump ফাঁকা; chip পড়া হয়নি |
| both halves are identical: the chip is probably smaller than the size entered | দুই অর্ধেক হুবহু এক: chip সম্ভবত দেওয়া আকারের চেয়ে ছোট |
| the backup has no ART/factory partition to compare | মিলিয়ে দেখার মতো ART/factory partition ব্যাকআপে নেই |
| partition '…' from the backup is blank or not in this dump | ব্যাকআপের partition '…' ফাঁকা বা এই dump-এ নেই |

## Profile ডেটা ও ফাইল

**করণীয়:** app আবার ইনস্টল বা database আবার sync করুন। ডেটা ফাইল হাতে বদলাবেন না।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| detection profiles must be a non-empty JSON list | detection profile অবশ্যই ফাঁকা নয় এমন JSON list হতে হবে |
| forbidden executable field: … | চালানোযোগ্য field নিষিদ্ধ: … |
| hardware list must be a JSON object with non-empty fields and rows | hardware list-এ fields ও rows-সহ JSON object থাকতে হবে |
| duplicate profile id: … | একই profile id দুবার: … |
| downloaded payload must be bytes | ডাউনলোড হওয়া ডেটার ধরন ভুল |
| written file verification failed | লেখা ফাইলের যাচাই ব্যর্থ |
| bad checksum file | checksum ফাইল ভুল |

## Key, serial transfer ও manifest

**করণীয়:** Key-র জন্য নতুন নাম বা সঠিক ফাইল দিন। XMODEM-এ কেবল ও baud দেখে আবার পাঠান। ফাইল না থাকলে আবার ব্যাকআপ নিন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| a key named … already exists; it will not be overwritten | … নামে key আগেই আছে; overwrite করা হবে না |
| the .pub file does not contain a recognised public key | .pub ফাইলে পরিচিত public key নেই |
| not a single valid public key line | সঠিক public key-এর একটি লাইন নয় |
| key generation failed: … | key তৈরি ব্যর্থ: … |
| no public key found next to the private key (…) | private key-এর পাশে public key পাওয়া যায়নি (…) |
| ssh-keygen could not run: … | ssh-keygen চালানো যায়নি: … |
| could not restrict permissions on the private key: … | private key-এর permission সীমিত করা যায়নি: … |
| XMODEM payload exceeds 128 bytes | XMODEM ডেটা 128 byte-এর বেশি |
| EOT not acknowledged by receiver | receiver ফাইল শেষ (EOT) নিশ্চিত করেনি |
| timed out waiting for receiver ('C' or NAK) | receiver থেকে 'C' বা NAK আসেনি |
| packet … not acknowledged after … retries | packet … … বার চেষ্টার পরও নিশ্চিত হয়নি |
| transfer aborted by receiver | receiver transfer বাতিল করেছে |
| unsupported or empty manifest | manifest ফাঁকা বা সমর্থিত নয় |
| missing backup file: … | ব্যাকআপ ফাইল নেই: … |
| empty backup file: … | ব্যাকআপ ফাইল ফাঁকা: … |
| manifest unreadable: … | manifest পড়া যায়নি: … |
| missing file: … | ফাইল নেই: … |
| bad checksum field: … | checksum field ভুল: … |
| unsafe component: … | অনিরাপদ অংশ: … |

## PC network সেটিং ও host key

**করণীয়:** app Run as administrator করুন, Ethernet adapter বাছুন, বা ncpa.cpl-এ হাতে IP দিন। SSH চালু আছে কিনা দেখুন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| adapter name contains unsupported characters | adapter-এর নামে অসমর্থিত অক্ষর আছে |
| invalid prefix length: … (expected 8-30) | prefix length ভুল: … (হতে হবে 8-30) |
| explicit user confirmation is required before changing adapter IP settings | adapter-এর IP বদলানোর আগে আপনার সম্মতি দরকার |
| failed to apply static IP (exit=…) | static IP বসানো যায়নি (exit=…) |
| gateway address cannot equal the PC static address | gateway ও PC-র static ঠিকানা একই হতে পারে না |
| gateway … is outside subnet … | gateway … subnet …-এর বাইরে |
| invalid gateway address: … | gateway ঠিকানা ভুল: … |
| malformed key | key-এর গঠন ভুল |
| the router did not present an SSH host key (is SSH enabled?) | রাউটার SSH host key দেয়নি (SSH চালু আছে কি?) |
| bad port | port ভুল |
| paramiko is required to scan SSH host keys | SSH host key পড়তে paramiko দরকার |
| receiver did not start the data phase | receiver ডেটা নেওয়া শুরু করেনি |
| receiver did not finish the batch | receiver transfer শেষ করেনি |

## Terminal, stock SSH ও restore

**করণীয়:** SSH key লগইন ও host key অনুমোদন করুন। একবারে একটি command। চলমান কাজ শেষ হতে দিন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| The terminal needs SSH key authentication (set a key in the router profile). | terminal-এর জন্য SSH key লাগবে (router profile-এ key দিন)। |
| SSH key file not found; check the key path in the router profile. | SSH key ফাইল পাওয়া যায়নি; router profile-এ key-এর path দেখুন। |
| empty command | command ফাঁকা |
| commands must be a single line of at most 2000 characters | command এক লাইনে সর্বোচ্চ 2000 অক্ষরের হতে হবে |
| The SSH host key of … has not been approved yet. | …-এর SSH host key এখনো অনুমোদন করা হয়নি। |
| The router's SSH host key changed or does not match the approved key. Do not continue unless you changed the router/firmware; re-verify the fingerprint. | রাউটারের SSH host key বদলেছে বা অনুমোদিত key-এর সাথে মেলে না। আপনি নিজে রাউটার বা firmware না বদলালে এগোবেন না; fingerprint আবার যাচাই করুন। |
| not a complete stock SSH database | stock SSH database অসম্পূর্ণ |
| bad database version | database version ভুল |
| record lacks brand, model or status | record-এ brand, model বা status নেই |
| unsafe command in … … | … …-এ অনিরাপদ command |
| commands without a source | command-গুলোর কোনো সূত্র নেই |
| cannot read /proc/mtd: … | /proc/mtd পড়া যায়নি: … |
| device reported no MTD partitions; a raw flash backup is not possible here | রাউটারে কোনো MTD partition নেই; raw flash ব্যাকআপ সম্ভব নয় |
| nothing could be backed up | কিছুই ব্যাকআপ করা যায়নি |
| restore needs explicit confirmation | restore-এর জন্য আপনার সম্মতি দরকার |
| the router could not read the uploaded archive; nothing was changed | রাউটার আপলোড করা archive পড়তে পারেনি; কিছু বদলায়নি |
| restore failed: … | restore ব্যর্থ: … |
| export content differs from what was previewed | export-এর লেখা preview-এর সাথে মেলে না |
| not a final state: … | এটি শেষ অবস্থা নয়: … |
| Router '…' already has an active operation: … | রাউটার '…'-এ আগে থেকেই একটি কাজ চলছে: … |
| settings file must contain a JSON object | settings ফাইলে JSON object থাকতে হবে |

## Database, driver ও network tool

**করণীয়:** ইন্টারনেট দেখে আবার sync করুন; পুরনো database থাকে। driver-এর জন্য .inf থাকা আলাদা ফোল্ডার দিন। scan শুধু নিজের LAN-এ চলে।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| version.json not found | version.json পাওয়া যায়নি |
| invalid version: … | version ভুল: … |
| profile file is too large | profile ফাইল অনেক বড় |
| profile file must contain a profile or a list of profiles | ফাইলে একটি profile বা profile-এর list থাকতে হবে |
| hardware list is incomplete | hardware list অসম্পূর্ণ |
| profile database must be a JSON list | profile database অবশ্যই JSON list হতে হবে |
| refusing to install an empty database | ফাঁকা database বসানো হবে না |
| no previous database version to roll back to | ফিরে যাওয়ার মতো আগের database নেই |
| already at oldest retained version | সবচেয়ে পুরনো সংরক্ষিত version-এই আছে |
| previous version is damaged: … | আগের version নষ্ট: … |
| copy verification failed | কপি যাচাই ব্যর্থ |
| is not in a private LAN range; the sweep only runs on your local network | এটি private LAN নয়; স্ক্যান শুধু local network-এ চলে |
| unsupported prefix length | এই prefix length সমর্থিত নয় |
| unsupported driver action: … | driver-এর এই কাজ সমর্থিত নয়: … |
| folder name contains quotes or unsafe characters | ফোল্ডারের নামে quote বা অনিরাপদ অক্ষর আছে |
| choose a dedicated subfolder rather than a bare drive root | drive-এর root নয়, আলাদা একটি ফোল্ডার বাছুন |
| driver folder does not exist: … | driver ফোল্ডার নেই: … |
| no .inf driver files found in: … | কোনো .inf driver ফাইল পাওয়া যায়নি: … |
| not a `ubus call system board` result | এটি `ubus call system board`-এর ফল নয় |
| network query failed: … | network তথ্য নেওয়া ব্যর্থ: … |
| OUI list looks truncated (… entries); not installed | OUI list অসম্পূর্ণ মনে হচ্ছে (…টি entry); বসানো হয়নি |
| private LAN addresses only | শুধু private LAN ঠিকানা চলবে |
| bad range | range ভুল |
| range too large | range অনেক বড় |
| the version list is not a JSON object | version list-এর গঠন ভুল |
| untrusted source: … | অবিশ্বস্ত উৎস: … |
| response too large | উত্তর অনেক বড় |

## ডাউনলোড ও firmware ফাইল

**করণীয়:** খারাপ ফাইল মুছে স্থির ইন্টারনেটে আবার নামান। size বা checksum না মিললে কখনো ব্যবহার করবেন না।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| download paused | ডাউনলোড থামানো আছে |
| expected checksum missing or malformed | প্রত্যাশিত checksum নেই বা ভুল |
| file not found: … | ফাইল পাওয়া যায়নি: … |
| size mismatch: … != … | ফাইলের আকার মেলেনি: … != … |
| not a regular file | এটি সাধারণ ফাইল নয় |
| file is outside the firmware library | ফাইলটি firmware library-র বাইরে |
| not a profiles.json document: … | এটি profiles.json নয়: … |
| missing or malformed sha256 | sha256 নেই বা ভুল |
| malformed image entry | image-এর তথ্য ভুল |
| file is empty or larger than the allowed firmware size | ফাইল ফাঁকা বা অনুমোদিত firmware আকারের চেয়ে বড় |
| this method has no documented upload file name | এই পদ্ধতির upload ফাইলের নাম নথিতে নেই |
| image does not fit this router or method | image এই রাউটার বা পদ্ধতির নয় |
| unsupported read | এই তথ্য পড়া সমর্থিত নয় |
| unsupported ubus call | এই ubus call সমর্থিত নয় |

## ঠিকানা ও সহায়ক প্রোগ্রাম

**করণীয়:** ঠিকানার format ঠিক করুন। nmrpflash বা ফাইলের checksum না মিললে ব্যবহার না করে আবার নামান।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| '…' is not a valid host name or IP address | '…' সঠিক host name বা IP ঠিকানা নয় |
| IPv4 address and a prefix of 0-32 are required | IPv4 ঠিকানা ও 0-32 prefix দরকার |
| traceroute could not run: … | traceroute চালানো যায়নি: … |
| use the form 192.168.1.10/24 or '192.168.1.10 255.255.255.0' | 192.168.1.10/24 বা '192.168.1.10 255.255.255.0' আকারে লিখুন |
| is outside the local network; probing is limited to private LAN addresses | local network-এর বাইরে; শুধু private LAN ঠিকানা পরীক্ষা করা যায় |
| at most … ports per check | একবারে সর্বোচ্চ …টি port |
| resolver returned no result | নামের কোনো ঠিকানা পাওয়া যায়নি |
| this file differs from the official OpenWrt checksum; it is damaged or altered | ফাইলটি OpenWrt-এর official checksum-এর সাথে মেলে না; নষ্ট বা বদলানো |
| the downloaded nmrpflash does not match the expected checksum; not used | ডাউনলোড করা nmrpflash-এর checksum মেলেনি; ব্যবহার করা হয়নি |
| nmrpflash.exe does not match the expected checksum; not used | nmrpflash.exe-র checksum মেলেনি; ব্যবহার করা হয়নি |
| cannot download nmrpflash (is the internet connected?): … | nmrpflash ডাউনলোড করা যায়নি (ইন্টারনেট চালু আছে?): … |

## Windows, নিরাপত্তা ও অন্যান্য

**করণীয়:** যে Windows user পাসওয়ার্ড সেভ করেছিল সেটিই ব্যবহার করুন, app সাধারণ ফোল্ডারে রাখুন, কেবল আবার লাগান। বারবার হলে Logs থেকে diagnostics নিয়ে GitHub issue খুলুন।

| ইরোর মেসেজ | বাংলা অর্থ |
|---|---|
| DPAPI is only available on Windows | DPAPI শুধু Windows-এ পাওয়া যায় |
| the credential file could not be read and could not be set aside; refusing to overwrite it | পাসওয়ার্ড ফাইল পড়া বা সরানো যায়নি; overwrite করা হবে না |
| invalid credential key | credential key ভুল |
| empty secret | পাসওয়ার্ড ফাঁকা |
| stored credential could not be decrypted (different Windows user or damaged data) | সেভ করা পাসওয়ার্ড খোলা যায়নি (অন্য Windows ইউজার বা নষ্ট ডেটা) |
| unsafe file name: … | অনিরাপদ ফাইলের নাম: … |
| reserved file name: … | সংরক্ষিত ফাইলের নাম: … |
| path escapes base directory: … | path অনুমোদিত ফোল্ডারের বাইরে যাচ্ছে: … |
| args must be a non-empty list of strings | args অবশ্যই ফাঁকা নয় এমন text list হতে হবে |
| program not allow-listed: … | এই প্রোগ্রাম অনুমোদিত তালিকায় নেই: … |
| cannot execute …: … | … চালানো যায়নি: … |
| receiver reported an error | receiver error জানিয়েছে |
| connection closed by the router | রাউটার সংযোগ বন্ধ করেছে |
| session ended | session শেষ হয়েছে |
| no stable version published | কোনো stable version প্রকাশিত হয়নি |
| no staged update for this version | এই version-এর কোনো প্রস্তুত update নেই |
| the staged installer file is missing | প্রস্তুত installer ফাইল নেই |
| snapshot has no executable | snapshot-এ কোনো executable নেই |
| no staged update found | প্রস্তুত কোনো update পাওয়া যায়নি |
| bad capability level: … | capability level ভুল: … |
| a reason is required unless supported | supported না হলে কারণ লিখতে হবে |
| vendor key already built in: … | vendor key আগে থেকেই আছে: … |
| invalid key or name | key বা নাম ভুল |
