# PDF.js Vue 组件库 - 使用文档

一个基于Vue 3和Arco Design Vue构建的专业PDF查看器组件库，提供丰富的交互功能和高度可定制的界面。

## 🌟 特性

### 核心功能
- ✅ **Vue 3组合式API**: 使用现代化的Vue 3开发
- ✅ **PDF.js增强引擎**: 基于Mozilla PDF.js v4.x
- ✅ **模块化设计**: 支持npm包导入和本地集成
- ✅ **TypeScript支持**: 完整的类型定义
- ✅ **响应式布局**: 适配各种屏幕尺寸

### PDF查看功能
- 📖 **多种显示模式**: 内嵌、模态框、全屏查看
- 🎨 **主题切换**: 明亮/暗黑主题支持
- 🔍 **文本搜索**: 全文搜索和高亮显示
- 📑 **页面导航**: 缩略图、书签、页面跳转
- ✨ **注释高亮**: 创建、编辑、删除高亮注释
- �️ **桌面端优化**: 完整的桌面端功能支持

### 自定义功能
- 🧩 **插槽系统**: 7个可自定义插槽
- ⚙️ **配置灵活**: 20+可配置选项
- 🎯 **事件系统**: 丰富的事件回调
- 🎭 **界面定制**: 工具栏、侧边栏完全可定制

## 🚀 快速开始

### 1. 环境要求
```json
{
  "node": ">= 16.0.0",
  "vue": ">= 3.3.0",
  "vite": ">= 4.0.0"
}
```

### 2. 准备PDF.js文件
将PDF.js构建文件复制到项目的public目录：
```bash
# 项目结构
public/
├── pdfjs/
│   ├── build/
│   │   ├── pdf.min.mjs
│   │   ├── pdf.worker.min.mjs
│   │   └── ...
│   ├── web/
│   │   ├── viewer.html
│   │   ├── viewer.mjs
│   │   └── ...
│   ├── interface/
│   │   ├── interface.mjs
│   │   └── index.js
│   └── ...
```

### 3. 安装基础依赖
```bash
# 只需要安装Vue和UI库
npm install vue@^3.3.4 @arco-design/web-vue@^2.54.3
```

### 4. 基础使用
```vue
<template>
  <div class="app">
    <!-- 基础PDF查看器 -->
    <PdfViewer 
      :pdf-url="pdfUrl"
      :options="viewerOptions"
      @document-loaded="onDocumentLoaded"
      @page-changed="onPageChanged"
    />
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import PdfViewer from './components/pdf-viewer/PdfViewer.vue'

// PDF文档URL
const pdfUrl = ref('/sample.pdf')

// 查看器配置
const viewerOptions = reactive({
  theme: 'light',           // 主题: 'light' | 'dark'
  showSidebar: true,        // 显示侧边栏
  showToolbar: true,        // 显示工具栏
  enableSearch: true,       // 启用搜索
  enableHighlight: true,    // 启用高亮
  locale: 'zh-CN',         // 语言设置
  viewerPath: '/pdfjs/web/viewer.html'  // PDF.js viewer路径
})

// 事件处理
function onDocumentLoaded(info) {
  console.log('文档加载完成:', info)
}

function onPageChanged(page) {
  console.log('当前页面:', page)
}
</script>
```

### 5. 项目配置
在`vite.config.js`中确保静态资源正确处理：
```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  server: {
    // 开发服务器配置
    host: '0.0.0.0',
    port: 3000
  },
  build: {
    // 确保PDF.js资源被正确复制
    copyPublicDir: true
  }
})
```

## 📖 完整示例

### 高级配置示例
```vue
<template>
  <div class="pdf-demo">
    <!-- 功能按钮 -->
    <a-space style="margin-bottom: 16px;">
      <a-button @click="showModal = true">模态框查看</a-button>
      <a-button @click="enterFullscreen">全屏查看</a-button>
      <a-upload @before-upload="handleFileUpload">
        <a-button>上传PDF</a-button>
      </a-upload>
    </a-space>

    <!-- 内嵌查看器 -->
    <PdfViewer 
      :pdf-url="currentPdf"
      :options="advancedOptions"
      :style="{ height: '600px' }"
      @document-loaded="onDocumentLoaded"
      @highlight-created="onHighlightCreated"
      @highlight-deleted="onHighlightDeleted"
      @error="onError"
    >
      <!-- 自定义导航面板 -->
      <template #navigation="{ currentPage, totalPages, emit }">
        <div class="custom-navigation">
          <a-input-number 
            v-model="currentPage" 
            :min="1" 
            :max="totalPages"
            @change="emit('goto-page', $event)"
          />
          <span> / {{ totalPages }}</span>
        </div>
      </template>

      <!-- 自定义搜索面板 -->
      <template #search="{ emit }">
        <a-input 
          v-model="searchText"
          placeholder="搜索文档内容..."
          @pressEnter="emit('search', searchText)"
        />
      </template>

      <!-- 自定义工具栏按钮 -->
      <template #toolbar-extra="{ emit }">
        <a-button @click="exportHighlights">导出高亮</a-button>
        <a-button @click="emit('print')">打印</a-button>
      </template>
    </PdfViewer>

    <!-- 模态框查看器 -->
    <a-modal 
      v-model:visible="showModal"
      :width="'80%'"
      :footer="null"
      title="PDF文档查看"
    >
      <PdfViewer 
        :pdf-url="currentPdf"
        :options="modalOptions"
        :style="{ height: '70vh' }"
      />
    </a-modal>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { Message } from '@arco-design/web-vue'
import PdfViewer from './components/pdf-viewer/PdfViewer.vue'

// 响应式数据
const currentPdf = ref('/sample.pdf')
const showModal = ref(false)
const searchText = ref('')

// 高级配置选项
const advancedOptions = reactive({
  theme: 'light',
  showSidebar: true,
  showToolbar: true,
  sidebarOpen: true,
  defaultPanel: 'navigation',
  enableSearch: true,
  enableHighlight: true,
  enableFullscreen: true,
  enableDownload: true,
  enablePrint: true,
  initialPage: 1,
  initialZoom: 'auto',
  locale: 'zh-CN',
  // 自定义样式
  containerStyle: {
    border: '1px solid #e5e5e5',
    borderRadius: '6px'
  }
})

// 模态框配置
const modalOptions = reactive({
  ...advancedOptions,
  showSidebar: false,
  enableFullscreen: false
})

// 事件处理函数
function onDocumentLoaded(info) {
  Message.success(`文档加载完成: ${info.title}`)
  console.log('文档信息:', info)
}

function onHighlightCreated(highlight) {
  Message.info('创建了新的高亮')
  console.log('新高亮:', highlight)
}

function onHighlightDeleted(id) {
  Message.info('删除了高亮')
  console.log('删除高亮ID:', id)
}

function onError(error) {
  Message.error(`加载失败: ${error.message}`)
  console.error('PDF加载错误:', error)
}

function handleFileUpload(file) {
  const blobUrl = URL.createObjectURL(file)
  currentPdf.value = blobUrl
  Message.success(`文件 "${file.name}" 已加载`)
  return false // 阻止默认上传
}

function enterFullscreen() {
  // 实现全屏逻辑
}

function exportHighlights() {
  // 导出高亮数据
  Message.info('高亮数据已导出')
}
</script>
```

## 🎛️ 配置选项

### 基础配置 (Options)
```typescript
interface PdfViewerOptions {
  // 外观设置
  theme?: 'light' | 'dark'                    // 主题模式
  locale?: string                             // 语言代码 (zh-CN, en-US等)
  
  // 布局控制
  showSidebar?: boolean                       // 显示侧边栏
  showToolbar?: boolean                       // 显示工具栏
  sidebarOpen?: boolean                       // 侧边栏默认展开
  defaultPanel?: 'navigation' | 'search' | 'highlights' | 'info'
  
  // 功能开关
  enableSearch?: boolean                      // 启用搜索功能
  enableHighlight?: boolean                   // 启用高亮功能
  enableFullscreen?: boolean                  // 启用全屏功能
  enableDownload?: boolean                    // 启用下载功能
  enablePrint?: boolean                       // 启用打印功能
  
  // 初始状态
  initialPage?: number                        // 初始页码
  initialZoom?: number | 'auto' | 'fit-width' // 初始缩放
  
  // 自定义样式
  containerStyle?: Record<string, string>     // 容器样式
  
  // 高级选项
  viewerPath?: string                         // 自定义viewer.html路径（默认: '/pdfjs/web/viewer.html'）
  workerSrc?: string                          // PDF Worker路径（默认: '/pdfjs/build/pdf.worker.min.mjs'）
}
```

### 主题配置
```javascript
// 明亮主题
const lightTheme = {
  theme: 'light',
  viewerPath: '/pdfjs/web/viewer.html',
  containerStyle: {
    backgroundColor: '#ffffff',
    border: '1px solid #e5e5e5'
  }
}

// 暗黑主题
const darkTheme = {
  theme: 'dark',
  viewerPath: '/pdfjs/web/viewer.html',
  containerStyle: {
    backgroundColor: '#1a1a1a',
    border: '1px solid #333333'
  }
}
```

## 🎯 事件系统

### 可用事件
```vue
<PdfViewer
  @document-loaded="onDocumentLoaded"     // 文档加载完成
  @document-error="onDocumentError"       // 文档加载错误
  @page-changed="onPageChanged"           // 页面变化
  @zoom-changed="onZoomChanged"           // 缩放变化
  @search-result="onSearchResult"         // 搜索结果
  @highlight-created="onHighlightCreated" // 创建高亮
  @highlight-updated="onHighlightUpdated" // 更新高亮
  @highlight-deleted="onHighlightDeleted" // 删除高亮
  @fullscreen-enter="onFullscreenEnter"   // 进入全屏
  @fullscreen-exit="onFullscreenExit"     // 退出全屏
  @ready="onViewerReady"                  // 查看器就绪
/>
```

### 事件数据结构
```typescript
// 文档加载事件
interface DocumentLoadedEvent {
  title: string
  author: string
  subject: string
  keywords: string
  creator: string
  producer: string
  creationDate: Date
  modificationDate: Date
  totalPages: number
  fileSize: number
  version: string
}

// 高亮事件
interface HighlightEvent {
  id: string
  type: 'highlight' | 'underline' | 'strikeout'
  page: number
  text: string
  color: string
  position: { x: number, y: number, width: number, height: number }
  created: Date
  modified: Date
}

// 搜索结果事件
interface SearchResultEvent {
  query: string
  results: Array<{
    page: number
    text: string
    position: { x: number, y: number }
  }>
  total: number
}
```

## 🧩 插槽系统

### 可用插槽
```vue
<PdfViewer>
  <!-- 导航面板插槽 -->
  <template #navigation="slotProps">
    <!-- 自定义导航内容 -->
  </template>
  
  <!-- 搜索面板插槽 -->
  <template #search="slotProps">
    <!-- 自定义搜索界面 -->
  </template>
  
  <!-- 高亮面板插槽 -->
  <template #highlights="slotProps">
    <!-- 自定义高亮列表 -->
  </template>
  
  <!-- 信息面板插槽 -->
  <template #info="slotProps">
    <!-- 自定义文档信息显示 -->
  </template>
  
  <!-- 工具栏额外按钮插槽 -->
  <template #toolbar-extra="slotProps">
    <!-- 自定义工具栏按钮 -->
  </template>
  
  <!-- 侧边栏完全自定义插槽 -->
  <template #sidebar="slotProps">
    <!-- 完全自定义侧边栏内容 -->
  </template>
  
  <!-- 空状态插槽 -->
  <template #empty>
    <!-- 自定义空状态显示 -->
  </template>
</PdfViewer>
```

### 插槽属性 (Slot Props)
```typescript
interface SlotProps {
  // PDF查看器实例
  pdfViewer: any
  
  // 文档信息
  documentInfo: DocumentInfo
  
  // 状态数据
  currentPage: number
  totalPages: number
  zoomLevel: number | string
  loading: boolean
  
  // 高亮数据
  highlights: HighlightEvent[]
  
  // 事件触发函数
  emitEvent: (eventName: string, ...args: any[]) => void
}
```

## ️ 开发指南

### 本地开发环境搭建
```bash
# 1. 创建项目目录
mkdir my-pdf-viewer
cd my-pdf-viewer

# 2. 复制PDF.js文件到public目录
cp -r /path/to/pdfjs-build/* ./public/pdfjs/

# 3. 安装依赖
npm install

# 4. 启动开发服务器
npm run dev

# 5. 构建生产版本
npm run build

# 6. 预览生产版本
npm run preview
```

### 目录结构
```
project-root/
├── public/
│   ├── pdfjs/                      # PDF.js构建文件
│   │   ├── build/
│   │   │   ├── pdf.min.mjs
│   │   │   ├── pdf.worker.min.mjs
│   │   │   └── ...
│   │   ├── web/
│   │   │   ├── viewer.html
│   │   │   ├── viewer.mjs
│   │   │   └── ...
│   │   ├── interface/
│   │   │   ├── interface.mjs
│   │   │   └── index.js
│   │   └── ...
│   └── sample.pdf                  # 示例PDF文件
├── src/
│   ├── components/
│   │   └── pdf-viewer/
│   │       ├── PdfViewer.vue           # 主组件
│   │       ├── panels/
│   │       │   ├── PdfNavigationPanel.vue  # 导航面板
│   │       │   ├── PdfSearchPanel.vue      # 搜索面板
│   │       │   ├── PdfHighlightsPanel.vue  # 高亮面板
│   │       │   └── PdfInfoPanel.vue        # 信息面板
│   │       └── mixins/
│   │           └── pdfViewerMixin.js       # 通用逻辑
│   ├── PdfViewerDemo.vue               # 演示组件
│   ├── App.vue                         # 根组件
│   └── main.js                         # 入口文件
├── package.json
├── vite.config.js
└── README.md
```

### 自定义开发
```vue
<!-- 创建自定义PDF组件 -->
<template>
  <div class="my-pdf-viewer">
    <PdfViewer
      :pdf-url="pdfUrl"
      :options="customOptions"
      @document-loaded="handleDocumentLoaded"
    >
      <!-- 自定义工具栏 -->
      <template #toolbar-extra="{ emitEvent }">
        <a-button @click="customFunction">
          自定义功能
        </a-button>
      </template>
    </PdfViewer>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import PdfViewer from '@/components/pdf-viewer/PdfViewer.vue'

const pdfUrl = ref('/your-document.pdf')

const customOptions = reactive({
  theme: 'light',
  showSidebar: true,
  viewerPath: '/pdfjs/web/viewer.html',
  enableCustomFeature: true  // 自定义选项
})

function handleDocumentLoaded(info) {
  // 处理文档加载
}

function customFunction() {
  // 自定义功能实现
}
</script>
```

## 🚢 部署说明

### 静态文件部署
```bash
# 构建生产版本
npm run build

# 部署到静态服务器
# 确保dist目录包含以下文件:
# - index.html
# - assets/ (JS/CSS文件)
# - pdfjs/ (PDF.js资源文件，从public目录自动复制)
```

### 文件准备清单
```bash
# 确保以下PDF.js文件存在于public/pdfjs/目录:
public/pdfjs/
├── build/
│   ├── pdf.min.mjs
│   ├── pdf.worker.min.mjs
│   └── pdf.sandbox.min.mjs
├── web/
│   ├── viewer.html
│   ├── viewer.mjs
│   ├── viewer.css
│   └── locale/
├── interface/
│   ├── interface.mjs
│   └── index.js
├── cmaps/
├── standard_fonts/
└── wasm/
```

### nginx配置示例
```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /path/to/dist;
    
    # 支持单页应用
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # PDF.js资源文件
    location /pdfjs/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
    
    # 支持PDF文件MIME类型
    location ~* \.pdf$ {
        add_header Content-Type application/pdf;
    }
}
```

## 🔧 故障排除

### 常见问题

1. **PDF文件无法加载**
   ```javascript
   // 检查CORS设置
   // 确保PDF文件URL可访问
   // 验证文件MIME类型为 application/pdf
   ```

2. **Worker加载失败**
   ```javascript
   // 确保PDF.js Worker文件路径正确
   const options = {
     workerSrc: '/pdfjs/build/pdf.worker.min.mjs'
   }
   ```

3. **字体渲染问题**
   ```javascript
   // 确保标准字体文件已部署
   // 检查网络请求是否成功加载字体
   ```

4. **桌面端性能问题**
   ```javascript
   // 使用压缩版PDF文件
   // 启用虚拟滚动
   // 限制同时渲染的页面数量
   ```

5. **PDF.js文件路径问题**
   ```javascript
   // 确保public/pdfjs目录结构正确
   // 检查viewerPath配置是否正确指向viewer.html
   const options = {
     viewerPath: '/pdfjs/web/viewer.html',
     workerSrc: '/pdfjs/build/pdf.worker.min.mjs'
   }
   ```

### 调试模式
```javascript
// 启用调试模式
const debugOptions = reactive({
  debug: true,              // 启用调试日志
  verboseLogging: true,     // 详细日志
  showPerformanceMetrics: true // 显示性能指标
})
```

## 📄 许可证

本项目基于 Apache 2.0 许可证开源。

## 🤝 贡献指南

欢迎提交Issues和Pull Requests！

### 开发流程
1. Fork本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启Pull Request

---

## 📞 支持与反馈

如有问题或建议，请通过以下方式联系：

- 📧 Email: your-email@example.com
- 🐛 Issues: [GitHub Issues](https://github.com/your-repo/issues)
- 📖 文档: [在线文档](https://your-docs-site.com)

**Happy Coding! 🎉**
