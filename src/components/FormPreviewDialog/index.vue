<!-- FormPreviewDialog.vue -->
<template>
    <el-dialog title="表单预览" v-model="isOpen" width="90%" max-width="1200px" :before-close="handleClose"
      :append-to-body="true">
      <!-- 设备切换栏 -->
      <div class="preview-device-switch">
        <el-radio-group v-model="currentDevice" size="medium">
          <el-radio-button label="pc">PC 端</el-radio-button>
          <el-radio-button label="mobile">手机端</el-radio-button>
        </el-radio-group>
      </div>
  
      <!-- 预览容器 -->
      <div class="preview-container">
        <div :class="['preview-content', currentDevice]" class=" preview-scroll">
          <div class="preview-form">
            <!-- 表单标题 -->
            <h2 class="form-title">
              {{ formTitle || '未命名表单' }}
            </h2>
  
            <!-- 表单描述 -->
            <div class="form-desc" v-if="formDescription">
              {{ formDescription }}
            </div>
  
            <!-- 表单组件列表 -->
            <div v-for="item in formComponents" :key="item.id" class="preview-form-item">
              <div class="preview-form-label">
                <span v-if="item.required" class="required-mark">*</span>
                {{ item.label || `未命名题目` }}
              </div>
  
              <!-- 组件预览 -->
              <div class="preview-form-content">
                <template v-if="item.type === 'radio'">
                  <el-radio-group>
                    <el-radio v-for="option in item.options" :key="option.value" :label="option.value">
                      {{ option.label }}
                    </el-radio>
                  </el-radio-group>
                </template>
                <template v-if="item.type === 'checkbox'">
                  <el-checkbox-group :style="{ display: item.layout === 'horizontal' ? 'flex' : 'block', gap: '16px' }">
                    <el-checkbox v-for="option in item.options" :key="option.value" :label="option.value">
                      {{ option.label }}
                    </el-checkbox>
                  </el-checkbox-group>
                </template>
                <template v-if="item.type === 'input'">
                  <el-input :placeholder="item.placeholder" />
                </template>
                <template v-if="item.type === 'textarea'">
                  <el-input type="textarea" :placeholder="item.placeholder" :rows="item.rows" />
                </template>
                <template v-if="item.type === 'select'">
                  <el-select :placeholder="item.placeholder" :multiple="item.multiple">
                    <el-option v-for="option in item.options" :key="option.value" :label="option.label"
                      :value="option.value" />
                  </el-select>
                </template>
              </div>
  
              <div class="preview-form-desc" v-if="item.description">
                {{ item.description }}
              </div>
            </div>
  
            <div class="preview-empty" v-if="formComponents.length === 0">
              <el-empty description="暂无表单组件" />
            </div>
          </div>
        </div>
      </div>
    </el-dialog>
  </template>
  
  <script setup>
  import { ref, watch } from 'vue';
  import { defineProps, defineEmits } from 'vue';
  import { ElEmpty } from 'element-plus';
  
  const props = defineProps({
    modelValue: { type: Boolean, required: true, default: false },
    formComponents: { type: Array, required: true, default: () => [] },
    formTitle: { type: String, required: false, default: '' },
    formDescription: { type: String, required: false, default: '' }
  });
  
  const emit = defineEmits(['update:modelValue', 'close']);
  const currentDevice = ref('pc');
  const isOpen = ref(props.modelValue);
  
  watch(() => props.modelValue, (newVal) => {
    isOpen.value = newVal;
  }, { immediate: true });
  
  const handleClose = () => {
    emit('update:modelValue', false);
    emit('close');
    currentDevice.value = 'pc';
  };
  </script>
  
  <style scoped>
  .preview-device-switch {
    margin-bottom: 16px;
    padding-bottom: 12px;
    border-bottom: 1px solid #ebeef5;
  }
  
  .preview-container {
    padding: 8px 0 20px;
    display: flex;
    justify-content: center;
    max-height: calc(100vh - 200px);
    overflow: hidden;
  }
  

  .preview-scroll {
    height: 480px;
    overflow-y: auto;
    overflow-x: hidden;
    scrollbar-width: thin;
    scrollbar-color: #c0c4cc #f5f5f5;
  }
  
 
  .preview-scroll::-webkit-scrollbar {
    width: 6px;
  }
  
  .preview-scroll::-webkit-scrollbar-track {
    background: #f5f5f5;
  }
  
  .preview-scroll::-webkit-scrollbar-thumb {
    background: #c0c4cc;
    border-radius: 3px;
  }
  
  .preview-scroll::-webkit-scrollbar-thumb:hover {
    background: #909399;
  }
  
  .preview-content {
    width: 100%;
    max-width: 1000px;
    box-sizing: border-box;
  }
  
  .preview-content.mobile {
    width: 375px;
    border: 12px solid #333;
    border-radius: 32px;
    padding: 20px;
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
    max-height: calc(100vh - 250px);
  }
  
  .preview-form {
    background: #fff;
    padding: 10px;
    border-radius: 8px;
    box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.05);
  }
  
  .form-title {
    text-align: center;
    margin-bottom: 16px;
    color: #333;
    font-size: 24px;
    font-weight: 600;
  }
  
  .form-desc {
    text-align: center;
    margin-bottom: 32px;
    color: #666;
    font-size: 16px;
    line-height: 1.5;
  }
  

  .preview-form-item {
    margin-bottom: 28px;
  }
  
  .preview-form-label {
    font-size: 16px;
    color: #333;
    margin-bottom: 8px;
    font-weight: 500;
  }
  
  .required-mark {
    color: #f56c6c;
    margin-right: 4px;
  }
  
  .preview-form-content {
    margin-bottom: 4px;
  }
  
  .preview-form-desc {
    font-size: 12px;
    color: #999;
    margin-top: 4px;
  }
  
  .preview-empty {
    text-align: center;
    padding: 40px 0;
  }
  
  /* 手机端适配 */
  .preview-content.mobile .preview-form {
    padding: 16px;
  }
  
  .preview-content.mobile .form-title {
    font-size: 20px;
    margin-bottom: 12px;
  }
  
  .preview-content.mobile .form-desc {
    font-size: 14px;
    margin-bottom: 24px;
  }
  
  .preview-content.mobile .preview-form-item {
    margin-bottom: 20px;
  }
  </style>
  