# PDF.js Vue 组件库 - 使用文档

一个基于Vue 3和Arco Design Vue构建的专业PDF查看器组件库，提供丰富的交互功能和高度可定制的界面。

## 🌟 特性

### PDF查看功能
- 🔍 **文本搜索**: 全文搜索和高亮显示
- 📑 **页面导航**: 缩略图、书签、页面跳转
- ✨ **注释高亮**: 创建、编辑、删除高亮注释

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

### 3. 基础使用
```vue
<template>
  <div>
    <div ref="pdfContainer" class="pdf-container" :style="containerStyle">
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const pdfContainer = ref(null)
const pdfViewer = ref(null)

// PDF查看器方法
async function loadPdf(url = props.url) {
  try {
    // 动态导入PDF.js模块
    const { EnhancedPDFViewer, MessageType } = await import('pdfjs-editor/interface')
    // 创建查看器实例
    pdfViewer.value = EnhancedPDFViewer.getInstance(pdfContainer.value, mergedOptions.value)
    await pdfViewer.value.loadPDF(url)
    
  } catch (error) {
    console.log(error)
  }
}

</script>
```

### 方法

#### 基础功能

- `loadPDF(pdfUrl)` - 加载PDF文件
- `reload()` - 重新加载当前PDF
- `destroy()` - 销毁查看器，清理资源

#### 导航控制

- `getCurrentPage()` - 获取当前页码
- `getPageCount()` - 获取总页数
- `goToPage(pageNumber)` - 跳转到指定页面
- `nextPage()` - 下一页
- `prevPage()` - 上一页

#### 缩放与旋转

- `setZoom(scale)` - 设置缩放级别
- `zoomIn()` - 放大
- `zoomOut()` - 缩小
- `rotatePages(rotation)` - 旋转页面
- `rotateCW()` - 顺时针旋转
- `rotateCCW()` - 逆时针旋转

#### 搜索与高亮

- `findText(text, options)` - 搜索文本
- `highlightText(text, options)` - 高亮文本
- `clearHighlight()` - 清除高亮
- `getHighlights()` - 获取所有高亮
- `clearHighlightById(id)` - 清除指定高亮
- `clearAllHighlights()` - 清除所有高亮

#### 注释功能

- `getAnnotations(pageNumber)` - 获取注释
- `addAnnotation(annotation)` - 添加注释
- `updateAnnotation(annotation)` - 更新注释
- `deleteAnnotation(annotationId)` - 删除注释

#### 文档信息

- `getDocumentInfo()` - 获取文档信息
- `getDocumentOutline()` - 获取文档大纲

#### 其他功能

- `downloadPdf()` - 下载PDF
- `printPdf()` - 打印PDF

### 事件

使用 `on()` 方法注册事件监听器：

```javascript
pdfViewer.on("pdfjs.highlightCreated", highlight => {
  console.log("创建了高亮:", highlight);
});
```

主要事件类型：

- `ready` - 查看器准备就绪
- `pdfjs.documentLoaded` - 文档加载完成
- `pdfjs.pageChanged` - 页面变更
- `pdfjs.pageRendered` - 页面渲染完成
- `pdfjs.highlightCreated` - 创建高亮
- `pdfjs.highlightRemoved` - 删除高亮
- `pdfjs.annotationAdded` - 添加注释
- `pdfjs.annotationUpdated` - 更新注释
- `pdfjs.annotationDeleted` - 删除注释

## 跨域支持

增强版查看器默认启用了以下参数以支持跨域PDF：

- `enableXfa: true`
- `disableRange: true`
- `postMessageTransfers: true`

这些参数有助于解决从不同域加载PDF时可能出现的问题。

## 浏览器兼容性

支持所有现代浏览器：
- Chrome
- Firefox
- Safari
- Edge (Chromium)

## 许可证

与 PDF.js 相同，本项目使用 Apache License 2.0 许可证。
