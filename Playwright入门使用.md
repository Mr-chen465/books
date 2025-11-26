# Playwright入门



## Playright简介

- 什么是playright？
  - 微软开源的跨浏览器自动化工具
  - 支持Chromium、WebKit、FireFox三大内核
  - 多语言支持（Python、Java、JavaScript、.Net）
  - 适用于E2E测试、爬虫开发、UI自动化、性能监控
- 前端接入的好处（未得到数据支持）
  - 手工测试时间缩短
  - 调试效率优化
  - 预防缺陷
  - 覆盖率提升（多浏览器）



### 基础使用



- 常用api/关键字讲解

  - test    [更多语法](https://playwright.dev/docs/api/class-test)  [Fixtures讲解](https://playwright.dev/docs/test-fixtures)

    ```javascript
    // async await确保运行顺序，不加会报错
    // 由于fixture缘故，每个test创建了一个单独页面实例page
    test('test name'， async ({ page }) => {
      await page.goto('xxx')
    })
    test.afterAll() // 所有测试后执行
    test.afterEach() // 单个测试后执行
    test.beforeAll() // 所有测试前执行
    test.beforeEach() // 单个测试前执行
    test.only() // 只运行
    test.fail() // 标记失败
    test.skip() // 跳过测试
    // describe 声明一组测试 tag标记
    test.describe('two tagged tests', {
      tag: '@smoke',
    }, () => {
      test('one', async ({ page }) => {
        // ...
      });
    
      test('two', async ({ page }) => {
        // ...
      });
    });
    ```

  - locator定位器 [更多指令](https://playwright.dev/docs/api/class-locator)

    ```javascript
    // locator(className、id、element)
    locator().check() // 复选框
    locator().click() // 单击元素
    locator().fill() // 输入文本
    locator().focus()
    locator().setInputFiles() // 选择上传的文件
    ```

    

  - expect断言，期望内容满足 [更多指令](https://playwright.dev/docs/test-assertions)

    ```javascript
    expect(locator).toBeChecked() // 是否复选
    expect(locator).toBeEnabled() // 是否启用
    expect(locator).toBeVisible() // 是否可见
    expect(locator).toContainText() // 是否包含文本
    expect(locator).toHaveAttribute() // 是否具有某些属性
    expect(locator).toHaveText() // 匹配文本
    expect(locator).toHaveValue() // 是否具有值
    expect(page).toHaveTitle() // 是否页面包含标题内容
    expect(page).toHaveURL() // 是否页面有url
    expect(response).toBeOK() // 状态是否ok
    expect(value).toBe() // 是否一样
    expect(value).toBeDefined()
    ```

    - poll 

      ```javascript
      // 将对函数进行轮询，直到它返回HTTP状态200
      await expect.poll(async () => {
        const response = await page.request.get('https://api.example.com');
        return response.status();
      }, {
        // Custom expect message for reporting, optional.
        message: 'make sure API eventually succeeds',
        // Poll for 10 seconds; defaults to 5 seconds. Pass 0 to disable timeout.
        timeout: 10000,
      }).toBe(200);
      ```

    - toPass，重试直至达到目标

      ```javascript
      await expect(async () => {
        const response = await page.request.get('https://api.example.com');
        expect(response.status()).toBe(200);
      }).toPass();
      // 可以指定自定义超时和重试间隔
      await expect(async () => {
        const response = await page.request.get('https://api.example.com');
        expect(response.status()).toBe(200);
      }).toPass({
        // Probe, wait 1s, probe, wait 2s, probe, wait 10s, probe, wait 10s, probe
        // ... Defaults to [100, 250, 500, 1000].
        intervals: [1_000, 2_000, 10_000],
        timeout: 60_000
      });
      ```

- 接口测试

  ```javascript
  test('API TEST', async({ request }) => {
  	const res = await request.get('xxxx')
    expect(res.status()).toBe(200)
    const test = await res.text()
    expect(text).toContain('name')
  })
  ```

  

- 跟踪执行的测试用例，查看应用程序截图、每个详细步骤演示，输出文件快照

  - 会生成运行快照，可通过命令查看，也可通过 [网址](https://trace.playwright.dev/) 上传文件查看

  - 可以通过代码记录指定测试执行

    ```javascript
    test.only('xxx', async ({}) => {
      await context.tracing.start({ snapshots: true, screenshots: true })
      // code ...
      await context.tracing.stop({ path: 'test-trace.zip'})
    })
    ```

- 运行指令

  - `pnpm playwright test` 运行测试用例

    ```javascript
    pnpm playwright test
    pnpm playwright test --workers 3  // 指定运行并行数量
    pnpm playwright test xxx.spec.ts  // 运行指定文件
    pnpm playwright test xxx1.spec.ts xxx2.spec.ts // 运行多个文件
    pnpm playwright test one two // 运行包含指定名称的测试文件
    pnpm playwright test -g "test title" // 运行测试标题包含指定内容的
    pnpm playwright test --project=chromium // 运行在指定的浏览器
    pnpm playwright test --headed // 运行在有头浏览器，默认是无头，简单来说就是是否在运行时打开浏览器
    pnpm playwright test xxx.spec.ts --debug // 运行指定文件进行调试
    pnpm playwright test --grep @fast // 运行指定标签
    pnpm playwright test --grep-invert @fast // 跳过运行指定标签
    ```

  - `pnpm playwright codegen`  测试用例生成器

    ```javascript
    pnpm playwright codegen --browser firefox // 指定浏览器运行
    pnpm playwright codegen --target javascript -o xxx.spec.js // 生成js代码到指定文件
    pnpm playwright codegen --device="iPhone 11" // 运行指定设备
    pnpm playwright codegen --color-scheme=dark // 指定暗黑/明亮风格
    // 进行登录操作，cookie信息会保存到auth.json文件中，注意：没有滑块验证等的登录流程
    pnpm playwright codegen --save-storage=auth.json https://xxxx.com
    // 使用该文件的cookie信息
    pnpm playwright codegen --load-storage=auth.json https://xxxx.com
    pnpm playwright codegen --help
    ```

  - `pnpm playwright show-report  ` 查看运行测试报告

  - `pnpm playwright show-trace xxx.zip` 查看运行结果快照

  - `pnpm playwright test --ui` 查看所有测试用例视图



### 项目配置config 

[更多配置](https://playwright.dev/docs/test-configuration)

```javascript
export default defineConfig({
  testDir: './e2e', // 项目目录
  fullyParallel: true, // 是否并行运行测试用例
  timeout: 10000, // 重试等待时间
  /* Fail the build on CI if you accidentally left test.only in the source code. */
  forbidOnly: !!process.env.CI, // CI出错
  retries: process.env.CI ? 2 : 0, // 重试次数
  /* Opt out of parallel tests on CI. */
  workers: 1,
  /* Reporter to use. See https://playwright.dev/docs/test-reporters */
  reporter: [
    ['html', { outputFolder: 'playwright-report', open: 'never' }],
    ['json', { outputFile: 'playwright-report/report.json' }],
  ], // 输出结果报告
  /* Shared settings for all the projects below. See https://playwright.dev/docs/api/class-testoptions. */
  use: {
    /* Base URL to use in actions like `await page.goto('/')`. */
    baseURL: 'http://localhost:3000',
    // 忽略 HTTPS 错误
    ignoreHTTPSErrors: true,
    /* Collect trace when retrying the failed test. See https://playwright.dev/docs/trace-viewer */
    trace: 'on-first-retry', // 失败时收集跟踪信息 on-first-retry 只在第一次收集 、off 关闭 、on 始终打开、 retain-on-failure 只在失败时收集，也可在运行命令加上 --trace xx参数即可生效
    video: 'on', // 录制视频打开，参数同trace
    launchOptions: {
      slowMo: 1000 // 慢动作
    },
     viewport: { width: 1440, height: 900 },
  },

  /* Configure projects for major browsers */
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },

    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },

    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },

    /* Test against mobile viewports. */
    // {
    //   name: 'Mobile Chrome',
    //   use: { ...devices['Pixel 5'] },
    // },
    // {
    //   name: 'Mobile Safari',
    //   use: { ...devices['iPhone 12'] },
    // },

    /* Test against branded browsers. */
    // {
    //   name: 'Microsoft Edge',
    //   use: { ...devices['Desktop Edge'], channel: 'msedge' },
    // },
    // {
    //   name: 'Google Chrome',
    //   use: { ...devices['Desktop Chrome'], channel: 'chrome' },
    // },
  ],

  /* Run your local dev server before starting the tests */
  // webServer: {
  //   command: 'npm run start',
  //   url: 'http://127.0.0.1:3000',
  //   reuseExistingServer: !process.env.CI,
  // },
})
```



### 编写测试用例



1. **页面基础功能**
   1. 页面加载、元素渲染、导航
   2. 验证 404 页面、权限控制
2. **核心用户交互**
   1. 表单提交、按钮点击、异步操作
   2. 数据筛选
3. **数据展示验证**
   1. API 数据渲染、缓存更新、错误处理
   2. 列表加载、空状态、错误提示
4. **边界条件** 
   1. 极端输入、并发操作、中断恢复
   2. 快速重复点击、网络断线
5. **视觉一致性**
   1. 布局偏移、响应式适配、多语言
   2. 移动端显示、字体渲染
6. **性能指标**
   1. 加载速度、资源体积、内存泄漏
   2. LCP 时间、JS 堆内存监控



## 集成AI工具Midscene

[官网](https://midscenejs.com/zh/integrate-with-playwright.html)

[浏览器插件](https://chromewebstore.google.com/detail/midscenejs/gbldofcpkknbggpkmbdaefngejllnief)

1. 配置OpenAI Key，`.env`文件

   ```javascript
   export OPENAI_API_KEY="xxxx"
   ```

   ![image-20250414092333561](/Users/lafeng/Desktop/Playwright入门使用.assets/image-20250414092333561.png)

2. 需要充值购买调用次数，不然使用会报错，**建议使用虚拟卡支付（上淘宝搜虚拟卡，问问店家是否支持，梯子要美国节点）**

   <img src="/Users/lafeng/Desktop/Playwright入门使用.assets/image-20250414094430540.png" alt="image-20250414094430540" style="zoom:33%;" />

   <img src="/Users/lafeng/Desktop/Playwright入门使用.assets/image-20250414094524908.png" alt="image-20250414094524908" style="zoom:33%;" />



## 常见问题

### 跳转测试环境报错

问题报错：

![image-20250414000042020](/Users/lafeng/Desktop/Playwright入门使用.assets/image-20250414000042020.png)

问题分析：无法跳转https环境， SSL证书无效或过期

方案解决：

1. 在测试文件配置

   ```javascript
   test.use({
     ignoreHTTPSErrors: true,
     baseURL: 'https://101.32.189.145:14082',
   })
   ```

2. 在`playwright.config.ts`中配置（推荐）

   ```javascript
   export default defineConfig({
     use: {
     	baseURL: 'https://101.32.189.145:14082',
       ignoreHTTPSErrors: true,  // 忽略 HTTPS 错误
     }
   })
   ```

   

### 登录态问题

登录比较麻烦的一点是登录滑块功能，跳过或者通过技术手段实现的，可采取以下暴力简单的方式：

在控制台输入以下代码后**刷新页面**

```javascript
const cookie = '' // 你的cookie，从步骤1获得

function setCookie(name, value, days) {
  let expires = ''
  if (days) {
    const date = new Date()
    date.setTime(date.getTime() + days * 24 * 60 * 60 * 1000)
    expires = '; expires=' + date.toUTCString()
  }
  document.cookie = name + '=' + (value || '') + expires + '; path=/'
}

cookie.split(';').forEach((x) => {
  const [key, value] = x.split('=')
  setCookie(key, value, 7)
})
```





## 推荐VSCode插件

[playwright test for vscode](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright)

![image-20250331181509735](/Users/lafeng/Desktop/Playwright入门使用.assets/image-20250331181509735.png)



## NextJs深度集成（方向）

- 页面路由测试
- 页面加载性能指标
  - TTFB
  - LCP、FCP、TTI
- 服务端渲染（SSR）性能测试
- 静态生成（SSG、ISR）验证
- 图片优化测试
- 代码拆分验证
- 



## 微前端架构测试（方向）

- 跨微应用路由测试
- 微应用间通信验证
- 动态加载处理策略
- 跨技术栈组件测试
- 样式隔离冲突
- 性能追踪方案
- 微前端专用调试面板
- CI/CD集成
