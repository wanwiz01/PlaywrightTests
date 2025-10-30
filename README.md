# Playwright .NET Test Project (PlaywrightTests)

[](https://playwright.dev/dotnet)

โปรเจกต์นี้สาธิตการตั้งค่าและรันเทสแบบ End-to-End (E2E) สำหรับแอปพลิเคชัน .NET โดยใช้ Playwright ประกอบด้วยคำแนะนำการตั้งค่าและตัวอย่างโค้ดสำหรับ MSTest, NUnit และ xUnit

-----

## 🚀 Getting Started: Installation & Setup

ทำตามขั้นตอนเหล่านี้เพื่อเตรียมโปรเจกต์ให้พร้อมรัน

### 1\. สร้าง Test Project ใหม่

เลือก Test Framework ที่คุณต้องการ (เลือก **หนึ่ง** อย่าง) เปิด Terminal ในโปรเจคแล้วรันคำสั่ง:

**MSTest**

```bash
dotnet new mstest -n PlaywrightTests
cd PlaywrightTests
```

**NUnit**

```bash
dotnet new nunit -n PlaywrightTests
cd PlaywrightTests
```

**xUnit**

```bash
dotnet new xunit -n PlaywrightTests
cd PlaywrightTests
```

**xUnit v3**

```bash
dotnet new xunit3 -n PlaywrightTests
cd PlaywrightTests
```

### 2\. ติดตั้ง Playwright Dependencies

ในโปรเจคของคุณ (สำหรับตัวอย่างนี้จะใช้ชื่อโปรเจค `PlaywrightTests`) ให้เพิ่ม Package ที่ตรงกับ Framework ที่คุณเลือก:

**MSTest**

```bash
dotnet add package Microsoft.Playwright.MSTest
```

**NUnit**

```bash
dotnet add package Microsoft.Playwright.NUnit
```

**xUnit**

```bash
dotnet add package Microsoft.Playwright.Xunit
```

**xUnit v3**

```bash
dotnet add package Microsoft.Playwright.Xunit.v3
```

### 3\. Build โปรเจกต์

ขั้นตอนนี้จำเป็นเพื่อให้ไฟล์ `playwright.ps1` ถูกสร้างขึ้นในไดเรกทอรี `bin`

```bash
dotnet build
```

### 4\. (สำคัญ) ติดตั้ง PowerShell 7

สคริปต์ของ Playwright (ที่อยู่ในโฟลเดอร์ `bin`) **ต้องการ PowerShell 7 (`pwsh.exe`)** ในการทำงาน

  * **ดาวน์โหลดและติดตั้ง:** [Install PowerShell on Windows](https://docs.microsoft.com/powershell/scripting/install/installing-powershell)

### 5\. ติดตั้ง Browsers

รันคำสั่งนี้เพื่อดาวน์โหลดเบราว์เซอร์ที่จำเป็น (Chromium, Firefox, WebKit)

> **หมายเหตุ:** คำสั่งด้านล่างนี้สมมติว่าโปรเจกต์ของคุณเป็น `net8.0` หากคุณใช้ .NETเวอร์ชันอื่น ให้เปลี่ยน `net8.0` ใน path ให้ตรงกับเวอร์ชันของคุณ (เช่น `net6.0`, `net48`)

```powershell
pwsh bin/Debug/net8.0/playwright.ps1 install
```

> **💡 ทางเลือกที่ง่ายกว่า (แนะนำ):**
> คุณสามารถติดตั้ง Playwright CLI แบบ global ซึ่งจะทำให้คำสั่งง่ายขึ้นมาก:
>
> ```bash
> # 1. ติดตั้งเครื่องมือ (ทำครั้งเดียว)
> dotnet tool install --global Microsoft.Playwright.CLI
> ```

> # 2\. จากนั้นคุณสามารถใช้คำสั่งนี้ได้เลย:
>
> playwright install
>
> ```
> ```

-----

## 🧪 Example Tests

แทนที่โค้ดในไฟล์ `UnitTest1.cs` ด้วยโค้ดตัวอย่างตาม Framework ที่คุณเลือก

### MSTest

```csharp
using System.Text.RegularExpressions;
using Microsoft.Playwright;
using Microsoft.Playwright.MSTest;

namespace PlaywrightTests;

[TestClass]
public class ExampleTest : PageTest
{
    [TestMethod]
    public async Task HasTitle()
    {
        await Page.GotoAsync("https://playwright.dev");

        // Expect a title "to contain" a substring.
        await Expect(Page).ToHaveTitleAsync(new Regex("Playwright"));
    }

    [TestMethod]
    public async Task GetStartedLink()
    {
        await Page.GotoAsync("https://playwright.dev");

        // Click the get started link.
        await Page.GetByRole(AriaRole.Link, new() { Name = "Get started" }).ClickAsync();

        // Expects page to have a heading with the name of Installation.
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Name = "Installation" })).ToBeVisibleAsync();
    } 
}
```

### NUnit

```csharp
using System.Text.RegularExpressions;
using System.Threading.Tasks;
using Microsoft.Playwright;
using Microsoft.Playwright.NUnit;
using NUnit.Framework;

namespace PlaywrightTests;

[Parallelizable(ParallelScope.Self)]
[TestFixture]
public class ExampleTest : PageTest
{
    [Test]
    public async Task HasTitle()
    {
        await Page.GotoAsync("https://playwright.dev");

        // Expect a title "to contain" a substring.
        await Expect(Page).ToHaveTitleAsync(new Regex("Playwright"));
    }

    [Test]
    public async Task GetStartedLink()
    {
        await Page.GotoAsync("https://playwright.dev");

        // Click the get started link.
        await Page.GetByRole(AriaRole.Link, new() { Name = "Get started" }).ClickAsync();

        // Expects page to have a heading with the name of Installation.
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Name = "Installation" })).ToBeVisibleAsync();
    } 
}
```

### xUnit

```csharp
using System.Text.RegularExpressions;
using Microsoft.Playwright;
using Microsoft.Playwright.Xunit;

namespace PlaywrightTests;

public class UnitTest1: PageTest
{
    [Fact]
    public async Task HasTitle()
    {
        await Page.GotoAsync("https://playwright.dev");

        // Expect a title "to contain" a substring.
        await Expect(Page).ToHaveTitleAsync(new Regex("Playwright"));
    }

    [Fact]
    public async Task GetStartedLink()
    {
        await Page.GotoAsync("https://playwright.dev");

        // Click the get started link.
        await Page.GetByRole(AriaRole.Link, new() { Name = "Get started" }).ClickAsync();

        // Expects page to have a heading with the name of Installation.
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Name = "Installation" })).ToBeVisibleAsync();
    } 
}
```

### xUnit v3

```csharp
using System.Text.RegularExpressions;
using Microsoft.Playwright;
using Microsoft.Playwright.Xunit.v3;

namespace PlaywrightTests;

public class UnitTest1: PageTest
{
    [Fact]
    public async Task HasTitle()
    {
        await Page.GotoAsync("https://playwright.dev");

        // Expect a title "to contain" a substring.
        await Expect(Page).ToHaveTitleAsync(new Regex("Playwright"));
    }

    [Fact]
    public async Task GetStartedLink()
    {
        await Page.GotoAsync("https://playwright.dev");

        // Click the get started link.
        await Page.GetByRole(AriaRole.Link, new() { Name = "Get started" }).ClickAsync();

        // Expects page to have a heading with the name of Installation.
        await Expect(Page.GetByRole(AriaRole.Heading, new() { Name = "Installation" })).ToBeVisibleAsync();
    } 
}
```

-----

## ධ Running Tests

รันเทสโดยใช้คำสั่ง `dotnet test` มาตรฐาน:

```bash
dotnet test
```

  * โดยปกติ เทสจะรันบน Chromium ในโหมด Headless (ไม่เปิดหน้าต่างเบราว์เซอร์)
  * ผลลัพธ์จะแสดงใน Terminal
  * คุณสามารถกำหนดค่าเบราว์เซอร์ได้ผ่านตัวแปร `BROWSER`

-----

## ⏺️ Generating Tests (Codegen)

Playwright มีเครื่องมือทรงพลังสำหรับบันทึกการกระทำของคุณและสร้างโค้ดเทสโดยอัตโนมัติ

### 1\. รัน Codegen

รันคำสั่งนี้ใน PowerShell 7 (pwsh) โดยแทนที่ `{your url}` ด้วย URL ของเว็บที่ต้องการเทส:

```powershell
pwsh bin/Debug/net8.0/playwright.ps1 codegen {your url}
```

ตัวอย่าง:

```powershell
pwsh bin/Debug/net8.0/playwright.ps1 codegen demo.playwright.dev/todomvc
```

### 2\. บันทึกเทส (Recording a Test)

คำสั่ง Codegen จะเปิด 2 หน้าต่าง:

1.  **Browser:** หน้าต่างเบราว์เซอร์สำหรับให้คุณโต้ตอบกับเว็บ
2.  **Playwright Inspector:** หน้าต่างที่แสดงโค้ด C\# ที่ถูกสร้างขึ้น

<!-- end list -->

  * **Record Actions:** เมื่อคุณคลิก พิมพ์ หรือโต้ตอบกับหน้าเว็บ โค้ดจะถูกสร้างขึ้นใน Inspector
  * **Add Assertions:** ใช้ปุ่มบน Toolbar ของ Inspector เพื่อเพิ่มการยืนยัน (เช่น 'assert visibility', 'assert text')
  * **Pick Locators:** คุณสามารถหยุด Record ชั่วคราว และใช้ปุ่ม 'Pick Locator' เพื่อชี้เมาส์ไปที่ Element ต่างๆ เพื่อหา Selector ที่ดีที่สุด
  * **Copy Code:** เมื่อเสร็จแล้ว กดปุ่ม 'Copy' ใน Inspector และนำโค้ดไปวางในไฟล์ `UnitTest1.cs` ของคุณ

-----

## 📚 Reference

  * **Official Playwright .NET Docs:** [https://playwright.dev/dotnet/docs/intro](https://playwright.dev/dotnet/docs/intro)
