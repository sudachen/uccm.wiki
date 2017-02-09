<img align=center src="https://lh3.googleusercontent.com/TLTAIrrUk5m1SWeHXBvZ8ddP6rk9tGYbeh1R2wf7beVQAjCrck9DwH07L3Y9qulbqeDH7KA62hBqXQA39UK8ld4YttF4yShP77bXe_tOidH9bBU0HOJdwndgTFKUN8Gxu9XVJ9TWb8A58bT98mkO-FyJ6VZGe43ALJaDjJve6886bI0ukYw5-2m4crVH0nILuW3ZNZjZmW7gMuj_s9t48bYZFfa0rpQufBLALMO4lM3i4lXZnq-jo2CdSLc10apezFFzOm8r0e1BJmoXqSMj9VdcZUGC1gvbQdrOOxxXyI_Bu-jKEBGm1R3Tcm_qyOz2Y8xQTpgam-0wfiyChirdHcSzW0iTJc_6pFB-KmkGglp8xx3Yr5J7OplFOIMABqlL2lM1xMBA0LS-tAr4ZUystMNDH7zGrs_vFeruvvxbF5IaPhnohpRb72Fln0rjia5YU2iF4Wbrs0nBQQtV-slO4lSbq5nqIPx2Pn0X5tyK0APrerrmaDQAqtLWG3uqlVLmaphhl-dlzopL3-F3BZW1BMGwYZgdyhTYfR1zu1H0MXoyubE3h0yY_aPNirSK6QUt0r5sOBH4p5LVsA9zFm_s6cWlU2jVRGVHV689xPr6RaXwnJ11bbRtBhlZx-DVDuMaHUURAJt0DaDa3bmUlZqJCpuz3kFvPusIFtLRhdGUxg=w1262" alt="image"/>

Изучая SDK для чипов от Nordic, и в очередной раз копируя файлы и настраивая билд я понял, что хватит - это всё как-то не серьёзно. Это работу должна делать программа. Прямо в первые дни года я сел и написал себе небольшую инструмент сильно упрощающую мне разработку под микроконтроллеры. Здесь я кратко расскажу о том для чего я сделал этот инструмент и что он может.  Как и всё чем я в основном занимаюсь - это эксперимент. На мой взгляд, весьма удачный, но я бы хотел узнать мнение и других людей, программирующих микроконтроллеры по работе или в качестве хобби.

Так сложилось, что я как исследователь занимаюсь в основном прототипированием. Создаю с нуля небольшие программы и устройства, позволяющие проверить идею и определить наилучший способ её реализации. В этом деле для меня важно максимально быстро и просто создавать множество небольших прототипов. При этом очень желательно, чтобы код мог скомпилироваться у любого другого человека ровно также и без необходимости повторять руками некоторую процедуру скачивания, инсталляции и конфигурации компонентов среды разработки, SDK, фреймворков и библиотек. К тому же это всё не должно требовать каких-то платных инструментов. Естественно, в репозитории должен быть только код прототипа. Никаких левых файлов, мигрирующих из проекта в проект или взятых из непонятно какой версии SDK вендора чипа.



Хоть прототипы и уникальны, они используют некий общий код для реализации типовых вещей, например, для отладочной печати или управления периферией. Такой код удобно реализовывать в виде атомарных модулей, решающих одну задачу. Однако при этом нужно избегать копирования файлов из проекта в проект, что крайне неэффективно и плодит множество копий с отличиями. Гораздо продуктивнее дорабатывать модули и исправлять в них ошибки так, чтобы изменения распространялись на все проекты.  Подключение же модуля должно быть максимально простым и автоматизированным. В результате я выбрал такой подход, при котором каждый модуль размещаются в своём репозитории на гитхабе и подключаeтся одной директивой #include. 

Главная идея - для сборки проекта нужен только исходный код и небольшой скрипт. Никаких дополнительных файлов конфигурации, никакой ручной работы по настройке. Вся конфигурация содержится в файлах исходного кода. Весь используемый инструментарий бесплатен и должен быть подтянут скриптом из интернета (по возможности)  и автоматически настроен.

Для начала, я хочу показать, как сделать простейший  пример зажигающий один светодиод.  Первое что нужно это каким-то образом получить скрипт uccm.cmd. Наиболее простой вариант скачать его с гитхаба в виде зип архива.  https://github.com/sudachen/uccm/blob/master/uccm100-dist.zip

В пустую ещё папку нового проекта кладётся uccm.cmd. Далее в дело вступает автоматика, однако потребуется установленный JRE 8 (Java Runtime).

`uccm -b pca10028 -y -n --edit`

<img src="https://lh3.googleusercontent.com/Ib8aTwbxXGMfJsdEOxDcpvy3ydHhnahep6c6Y4cFDAoYbUKbbAsRSA9qOyQaGog-k09Y3T8PUr6exafvSH5Fj0gHKThlF7LKyhh7VuiO1f-YdFPm4S7akAc72jZJnPtImqeBJc6CcVVxZYCBESmP5kc5B17lYYphFTuwuIchHRpHfop92i7kpnG3mgKfIitWRwC5Pf2vJNK3TfvVU3cc0zqR5_r6D5PAQ-508qCdhWjXl2ZP6R0B_T2wIwfEcrHrSgrxdOJidCHvWMGVY4GsU5NLP_mkByJtn1R_7xmQgcYmClZnWdkr7BKm112QGCfn1tmRO86fgf4K99yiKmGRRpEBsO9kA3IxGWF3A-LL0UKroV0lE-OBvo0xHp2TS5rWNMAbEcpZIebmJT93_s2BHZPI7LYAfcRkMeiYkkmJhg88bPFFTQKDLwnnDRvWZ1QSxnb9K8Fyv1XTN8TWVknj6lun4mPA-tgkiDhzn0Aepj3uSEQ8rGSM1YgUrOnEB7B6rgmdR7YxF86PZLXrrE0crynefpxZ_TmXQukd9ecDjXsv_iQNQ3FPRnylMw8MA1Wy3XJ0eKj6LtzivJBc9QdAFZqukfTQ-uqniu9dc6hR3vxDWdz3_ndZe2yHpTzYcSgqSGvT_VHG7qLlvExHbfeigP8I9l5QFjHxutZHahymcQ=w1262-h893-no" alt="image"/>

Все параметры скрипта можно посмотреть, запустив его без аргументов. В данном случае создаётся main.c файл, проект конфигурируется под девкит PCA10028 от Nordic, построенный на базе чипа nRF51422. Так же скрипту разрешается скачать и установить необходимые инструменты разработки и SDK вендора чипа.

Последний параметр говорит запустить редактор кода.

Если девкит не подключен к компьютеру, сейчас самое время его подключить и, если это первое его подключение, подождать пока операционная система его распознает. 

Чипы от Nordic не просто микроконтроллеры ARM C-M, они имеют встроенный радиоканал с поддержкой BLE. Для работы с BLE используется специальная прошивка от вендора. Эта прошивка (софтдевайс) располагается в начале памяти чипа, и потому если проект сконфигурирован с поддержкой BLE, а так оно по умолчанию и есть, эта прошивка должна быть залита на чип до загрузки кода самого проекта. Параметры софтдевайса определяют размещение памяти в проекте, поэтому чип надо прошивать именно той версией софтдевайса, с которым сконфигурирован проект. Сделать это требуется один раз и довольно просто.

`uccm --program--softdevice`

Теперь можно нажать в редакторе кнопку запустить. Это запустит компиляцию проекта и загрузку построенной прошивки на девкит.

<img src="https://lh3.googleusercontent.com/lpjT-DkzaTImGOrhqjniNyh0Soih-U6BMSZtCMibJOHwe3J8K8Wr6Rj0AU72KOnII01BAUD3PBcMO6620fck5YQsIBnjvdNqB-CDIH3hFkfMqUgDCz6WQGGOuskaDsmJ6DQm3hoLrYxE7jNIgEAQZc4wrweiRACeowgK7CIzbj8I6S_lpdm6kYVDmGsysMNprdlnEzLZbT7xOtU-ek_MgPl8dyfasC9TU84CFpSKpLYcsWu-u07JMn5yMCb21SWcTVu2HdTAOxYspImD4rvXg9P0ZkaYiJSzdgN9Icd8_8XHEtMY3W3x78lef6_HQc5CuSgUE8oimN9upZ71XrWpc-XMYuE9YRna5Pc4RxnvfJeEqJHi0SEPfqzGc6Npl7tPSmcMZwMinhORmmR9N0aetGOdtNx8vtfT3b4bWH52PxfszXljHlXmpuzCoAaxwq78M0iDFlJbWUDHoYX1C4T6MI9sP0KRwL4JOfvS8oUh3gtHmztZr3lWFjcd28RAxx0RHrTfO8zqN8ItTAS47xLPBPelMUGBimrtmiioFlpBCq3IE0zocHCTGo0R-mqnfgvoORYHdJCm80jX1Hx1XPcV8XIQaA4xqwG-Dz39v-mcXZG0UFmW9auF-Bt8d_xuwN0lKJTvNwFpr7QMofQJlxrCH7AHClgKKSiKQSTH_LzMeg=w1216-h886-no" alt="image"/>

Если всё получилось, то девкит должен зажечь светодиод.

Теперь я расскажу немного про модули. На самом деле это очень важный элемент концепции моего инструмента. Он позволяет строить прототипы используя готовые функциональные блоки, быстро и очень просто, и не требует дополнительной работы по получению и настройке модуля от программиста.

Давайте сделаем классический helloworld. В принципе девкит имеет виртуальный последовательный-порт доступный по USB, но его использование сопряжено с рядом неудобств. Более просто и беспроблемно, с точки зрения влияния на работу прошивки, использовать для отладочной печати механизм SEGGER RTT. (Real Time Terminal). Этот механизм используется утилитой JLinkRTTViewer, входящей в пакет программного обеспечения отладчика SEGGER J-Link.

Я сделал небольшой модуль, который использует RTT для отладочной печати. Но в принципе эту печать можно сделать любым способом, надо просто написать соответствующий модуль.

Редактор кода остался открыт с предыдущего примера. Давайте немного изменим файл main.c.

Во-первых, добавим строчку
`#include <~sudachen/uc_jprint/import.h>`

Это укажет uccm загрузить модуль из гитхаб репозитория uc_jprint  пользователя sudachen.

Во-вторых, напечатаем классический hello
`PRINT("hello world!");`

Теперь надо сделать ребилд. Ребилд в редакторе настроен так, что он делает реконфигурацию проекта, а именно это нужно для подключения новых модулей. Но запускать новую прошивку пока рано, сначала надо запустить RTT вйювер. Для этого в терминале, в каталоге проекта надо выполнить команду

`uccm --rtt-view`

Теперь жмём в редакторе на кнопку запустить (или Ctrl-R). В консоли будет hello world! 

<img src="https://lh3.googleusercontent.com/D5cYwJbLeAQBl9xka1Pq7GyKYoAE3Oer6aUuGNB5qtAlhaK4G1gCV0OVm6rXRZyk7fkSCZ0oGodvw4yYyNq0RKThRbEMP6JZNayO1xk18PMNeQRmiIuQkSLMqCaHLBKoh1jJ-8ZjCGwxmXMxeFrhM8Z9aGH8xaxIVEQFY_dpHe79h8Fyanw47Z8o50aRMrXiG1u6oaoTL3w3fiSF8kePcNHwhKSo8JokVUV9ObgHuYCc1X9FUcidefM9fsdOhW8JqgpBxWoVL9Ydj_7qIXRBDO5eWbFZWmQisTHkcOqP0SW1JI5APHIm1-uPeAM16F9Bk9p5WyZQFZJmR0Z7nl1FFTqTmiVvvxt0MqZ8fLCiJ3pWvpKyRPnC1aifS62j9-3ogzjEKncYKrFLqbWb-HeV2AjUKrgLyrZzgEUmlLWQ9TkB3J8mQtCES2fqaJmse7bdYRRYxPV86UscLXjdBbr9LGrSO2E2wIRWfBZTb5FyI3YEBxn4imT5LazloK92LjXx9cn5taD3eJelKolvhA3n6D1ECPR1Bpt4jPi8gfYO4q6ubCaFMdZq9LwJgszNCZJgtUdFperOm6v5Ix8Fxlb-illI7L0QJpNuw2P4c5-B1VwzWQFIStMZ6FwUSzPT5AShRAlV166gTlw650rRzxQFe6z3TkPlNYk_KBur8S4vvw=w1265-h893-no" alt="image"/>
