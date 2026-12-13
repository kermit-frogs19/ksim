## Комп'ютерні системи імітаційного моделювання
## СПм-25-1, **Селюков Вадим Геннадійович**
### Лабораторна робота №**4**. Моделювання у середовищі CoppeliaSim

[https://github.com/kermit-frogs19/ksim/tree/main/var2/lab4](https://github.com/kermit-frogs19/ksim/tree/main/var2/lab4)

<br>

### Варіант 5, робот Pioneer P3DX у середовищі CoppeliaSim

<br>

### 1. Мета роботи
Ознайомитися з можливостями середовища робототехнічного моделювання CoppeliaSim, навчитися використовувати готові моделі та компоненти і змінювати логіку їхньої роботи, а також отримати уявлення про синтаксис мови Lua.

### 2. Завдання
Загальна частина роботи полягає в тому, щоб додати на нову сцену мобільного робота Pioneer P3DX, поставити перед ним перешкоду і перевірити, як зміниться напрямок його руху, а також додати на робота камеру, зображення з якої виводиться користувачеві в окремому вікні.

Завдання за варіантом 5: додати вікно з двома повзунками для керування швидкістю обертання коліс.

Роботу виконано в CoppeliaSim Edu 4.11. Файл сцени Pioneer - variant 5.ttt доступний за [посиланням](Pioneer%20-%20variant%205.ttt).

<br>

### 3. Порядок виконання роботи

### 3.1. Робот і перешкода
На сцену з розділу моделей robots/mobile додано робота Pioneer P3DX. Він рухається на двох колесах, швидкість кожного з яких задає вбудований скрипт робота за алгоритмом Брайтенберга. На роботі встановлено 16 ультразвукових датчиків, з яких у скрипті використовуються вісім передніх, що дивляться в різні боки від 90° ліворуч до 90° праворуч. Кожен датчик дає значення від 0 до 1: нуль, якщо перешкода далі за 0,5 м, і одиницю, якщо вона ближче за 0,2 м. Швидкість кожного колеса дорівнює базовій швидкості (4 рад/с), до якої додаються значення датчиків, помножені на від'ємні коефіцієнти з двох наборів, braitenbergL для лівого колеса і braitenbergR для правого.

Стандартна підлога сцени має розмір 5 × 5 м, тому по її краях додано чотири низькі стінки, щоб робот не з'їжджав з підлоги. Перед роботом на відстані 1,6 м поставлено стіну завдовжки 1 м з розділу моделей infrastructure/walls. Стіну зміщено на 25 см убік від осі руху робота. В оригінальному скрипті набори коефіцієнтів дзеркальні: датчики лівого боку сильніше гальмують праве колесо, а датчики правого боку ліве, тому робот повертає від перешкоди. Якщо ж робот під'їжджає точно до середини стіни, ліві й праві датчики дають однакові значення, обидва колеса гальмуються однаково, і робот зупиняється перед стіною, не обравши напрямок. Із зміщенням стіни робот під'їжджає до неї трохи збоку і через 4-6 секунд після запуску повертає від неї та їде далі.

![Сцена перед запуском: робот, стіна перед ним і вікно камери](scene.png)

### 3.2. Камера на роботі
До робота додано камеру robotCamera. Вона розташована спереду над корпусом, на 0,15 м уперед і 0,25 м угору від центру робота, і дивиться в напрямку руху. В ієрархії сцени камера є дочірнім об'єктом PioneerP3DX, тому рухається і повертає разом з роботом. Для виведення зображення додано плаваюче вікно (Floating view), пов'язане з цією камерою: у ньому видно, що бачить робот під час руху.

![Ієрархія сцени: камера robotCamera у складі робота PioneerP3DX](hierarchy.png)

### 3.3. Вікно з повзунками
У скрипті робота замість однієї базової швидкості 4 рад/с для обох коліс тепер використовуються дві, окремо для лівого і правого колеса. Їх задають повзунки у вікні «Wheel speed», яке створюється за допомогою модуля simUI під час запуску симуляції і закривається після її зупинки. Кожен повзунок змінює швидкість свого колеса від 0 до 8 рад/с, а під ним видно поточне значення. При переміщенні повзунка викликається функція, яка оновлює швидкість:
<pre>
function leftSpeedChanged(ui, id, value)
    v0Left = value / 10
    simUI.setLabelText(ui, 11, string.format("%.1f rad/s", v0Left))
end
</pre>
Алгоритм Брайтенберга при цьому залишився без змін: повзунки задають лише базову швидкість коліс, від якої датчики, як і раніше, віднімають свій внесок біля перешкод:
<pre>
    vLeft = v0Left
    vRight = v0Right
</pre>
Тому робота можна вести повзунками, і він все одно сам повертає від стін. При однаковій швидкості обох коліс (4,0 рад/с) робот їде прямо.

![Симуляція з вікном повзунків, обидва колеса 4,0 рад/с](sliders_default.png)

Якщо задати різну швидкість, наприклад 6,0 рад/с для лівого колеса і 2,0 рад/с для правого, робот рухається по дузі в бік повільнішого колеса, тобто праворуч.

![Ліве колесо 6,0 рад/с, праве 2,0 рад/с: робот рухається по дузі](sliders_turn.png)

При однакових значеннях повзунків робот під'їжджає до стіни і повертає від неї.

![Робот повертає від стіни](avoid.png)

<br>

### 4. Вихідний код
Повний скрипт робота (скрипт об'єкта PioneerP3DX):
<pre>
import 'sim-2'
simUI = require 'simUI'

-- This is a very simple EXAMPLE navigation program, which avoids obstacles using the Braitenberg algorithm

function sysCall_init() 
    local robot=sim.self:getObject('..')
    local obstacles = sim.scene:createObject({type = 'collection'})
    obstacles:addItem(-1, {mode = 'all'})
    obstacles:removeItem(robot, {mode = 'tree'})
    usensors = {}
    for i = 1, 16 do
        usensors[i] = sim.self:getObject("../ultrasonicSensor", {index = i - 1})
    end
    
    motorLeft = sim.self:getObject("../leftMotor")
    motorRight = sim.self:getObject("../rightMotor")
    noDetectionDist = 0.5
    maxDetectionDist = 0.2
    detect = {0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}
    braitenbergL = {-0.2, -0.4, -0.6, -0.8, -1, -1.2, -1.4, -1.6,  0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0}
    braitenbergR = {-1.6, -1.4, -1.2, -1, -0.8, -0.6, -0.4, -0.2,  0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0}
    v0Left = 4
    v0Right = 4

    ui = simUI.create([[&lt;ui title="Wheel speed" closeable="false" resizable="false" layout="form" placement="relative" position="20,20"&gt;
        &lt;label text="Left wheel:"/&gt;
        &lt;hslider id="1" minimum="0" maximum="80" on-change="leftSpeedChanged"/&gt;
        &lt;label text=""/&gt;
        &lt;label id="11" text="4.0 rad/s"/&gt;
        &lt;label text="Right wheel:"/&gt;
        &lt;hslider id="2" minimum="0" maximum="80" on-change="rightSpeedChanged"/&gt;
        &lt;label text=""/&gt;
        &lt;label id="12" text="4.0 rad/s"/&gt;
    &lt;/ui&gt;]])
    simUI.setSliderValue(ui, 1, v0Left * 10)
    simUI.setSliderValue(ui, 2, v0Right * 10)
end

function leftSpeedChanged(ui, id, value)
    v0Left = value / 10
    simUI.setLabelText(ui, 11, string.format("%.1f rad/s", v0Left))
end

function rightSpeedChanged(ui, id, value)
    v0Right = value / 10
    simUI.setLabelText(ui, 12, string.format("%.1f rad/s", v0Right))
end

function sysCall_actuation() 
    for i = 1, 16 do
        local dist = usensors[i].detectedDistance
        if usensors[i].detectedObject and (dist &lt; noDetectionDist) then
            if (dist &lt; maxDetectionDist) then
                dist = maxDetectionDist
            end
            detect[i] = 1 - ((dist - maxDetectionDist) / (noDetectionDist - maxDetectionDist))
        else
            detect[i] = 0
        end
    end
    
    vLeft = v0Left
    vRight = v0Right
    
    for i = 1, 16, 1 do
        vLeft = vLeft + braitenbergL[i] * detect[i]
        vRight = vRight + braitenbergR[i] * detect[i]
    end
    motorLeft.targetVelocity = vLeft
    motorRight.targetVelocity = vRight
end

function sysCall_cleanup()
    simUI.destroy(ui)
end
</pre>

<br>

### 5. Висновки
У роботі створено сцену CoppeliaSim з роботом Pioneer P3DX, стіною перед ним і камерою на роботі, зображення з якої виводиться в окремому вікні. За варіантом додано вікно з двома повзунками, які задають базову швидкість лівого і правого колеса від 0 до 8 рад/с. При однакових значеннях робот їде прямо, а при різних рухається по дузі в бік повільнішого колеса. Об'їзд перешкод за алгоритмом Брайтенберга продовжує працювати, бо датчики зменшують швидкість відносно значень, заданих повзунками. Також з'ясовано, що цей алгоритм не обирає напрямок, коли перешкода розташована точно симетрично: якщо робот під'їжджає перпендикулярно до середини стіни, обидва колеса гальмуються однаково, і робот зупиняється. З мови Lua в роботі використано функції, які CoppeliaSim викликає на різних етапах симуляції (`sysCall_init`, `sysCall_actuation`, `sysCall_cleanup`), таблиці для наборів коефіцієнтів і модуль simUI для створення елементів інтерфейсу.
