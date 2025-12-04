<template>
    <div class="form-builder">
      <!-- 1. 头部导航栏 -->
      <el-header class="header">
        <h1>表单生成器</h1>
        <div class="actions">
          <el-button type="success" style="margin-left: 10px;" plain size="large"
            @click.stop="openPreview">预览表单</el-button>
          <el-button type="primary" plain size="large" @click.stop="saveForm">保存表单</el-button>
  
        </div>
      </el-header>
  
      <!-- 主体内容区 -->
      <el-container class="main-container">
        <!-- 2. 题目组件库 -->
        <el-aside width="280px" class="left-aside">
          <div class="section-title">题目组件库</div>
  
          <draggable class="component-list" :group="{ name: 'library', pull: 'clone', put: false }" ghost-class="ghost"
            :sort="false" @start="onDragStart" item-key="id">
            <div class="component-item" v-for="component in componentTypes" :key="component.type"
              @click.stop="addComponent(component)" :id="component.id">
              <el-popover placement="right" :width="400" trigger="hover">
                <template #reference>
                  <span class="component-name">{{ component.name }}</span>
                </template>
                <el-card style="max-width: 480px">
                  <template #header>
                    <div class="card-header">
                      <span>{{ component.name }}</span>
                    </div>
                  </template>
                  <p>这是{{ component.name }}的详细介绍</p>
                </el-card>
              </el-popover>
            </div>
          </draggable>
  
        </el-aside>
  
        <!-- 3. 中间表单内容区 -->
        <el-main class="middle-main">
          <div class="form-preview">
            <div class="form-title">
              <el-input v-model="formTitle" placeholder="请输入表单标题" class="title-input" />
            </div>
            <div class="form-description">
              <el-input v-model="formDescription" placeholder="请输入表单描述（可选）" type="textarea" rows="2" />
            </div>
            <div class="form-components" @dragover.prevent @drop="handleDrop($event)">
  
              <draggable v-model="formComponents" :group="{ name: 'formComponents', put: true }" ghost-class="ghost"
                animation="150" class="component-list" @start="onComponentDragStart" @end="onComponentDragEnd"
                item-key="id">
  
                <!-- 表单组件列表 -->
                <div class="form-component-item" v-for="(item, index) in formComponents" :key="item.id"
                  @click="selectComponent(item.id)">
                  <div class="component-item-actions">
                    <el-icon class="drag-icon" title="拖拽调整顺序">
                      <ElIconConnection />
                    </el-icon>
                    <el-icon class="delete-icon" @click.stop="confirmDelete(index)" title="删除组件">
                      <ElIconDelete />
                    </el-icon>
                  </div>
                  <!-- 组件内容预览 -->
                  <div class="component-preview">
                    <div class="component-header">
                      <span class="component-required" v-if="item.required">*</span>
                      <span class="component-index">{{ index + 1 }}.</span>
                      <el-input v-model="item.label" class="component-label-input" placeholder="请输入题目" />
                    </div>
                    <div class="component-content">
                      <div class="component-preview-content">
                        <template v-if="item.type === 'radio'">
                          <el-radio-group v-model="item.defaultValue">
                            <draggable v-model="item.options" class="option-list" ghost-class="ghost" @start="drag = true"
                              @end="drag = false">
                              <div class="option-item" v-for="(option, optIndex) in item.options" :key="optIndex">
                                <el-radio :label="option.value">{{ option.label }}</el-radio>
                                <el-icon class="delete-icon" @click.stop="deleteOption(item, optIndex)" title="删除">
                                  <ElIconDelete />
                                </el-icon>
                              </div>
                            </draggable>
                          </el-radio-group>
                          <el-button type="text" icon="Plus" class="add-option-btn" @click="addOption(item)">
                            添加选项
                          </el-button>
                        </template>
                        <template v-if="item.type === 'checkbox'">
                          <el-checkbox-group v-model="item.defaultValue">
                            <draggable v-model="item.options"
                              :class="`${item.layout === 'vertical' ? 'option-list' : 'option-list-horizontal'}`"
                              ghost-class="ghost" @start="drag = true" @end="drag = false">
                              <div class="option-item" v-for="(option, optIndex) in item.options" :key="optIndex">
                                <el-checkbox :label="option.value">{{ option.label }}</el-checkbox>
                                <el-icon class="delete-icon" @click.stop="deleteOption(item, optIndex)" title="删除">
                                  <ElIconDelete />
                                </el-icon>
                              </div>
                            </draggable>
                          </el-checkbox-group>
                          <el-button type="text" icon="Plus" class="add-option-btn" @click="addOption(item)">
                            添加选项
                          </el-button>
                        </template>
                        <template v-if="item.type === 'input'">
                          <el-input :placeholder="item.placeholder" />
                        </template>
                        <template v-if="item.type === 'textarea'">
                          <el-input type="textarea" rows="3" :placeholder="item.placeholder" />
                        </template>
                        <template v-if="item.type === 'select'">
                          <el-select :placeholder="item.placeholder">
                            <el-option v-for="option in item.options" :key="option.value" :label="option.label"
                              :value="option.value"></el-option>
                          </el-select>
                        </template>
                      </div>
                    </div>
                  </div>
                </div>
  
  
              </draggable>
  
              <!-- 空状态-->
              <div class="empty-state" v-if="formComponents.length === 0">
                <el-empty>
                  <template #description>
                    <span style="font-size: 20px;color: #999;">
                      从左侧拖拽组件到这里
                    </span>
                  </template>
                </el-empty>
              </div>
            </div>
          </div>
        </el-main>
  
        <!-- 4. 设置区 -->
        <el-aside width="400px" class="right-aside">
          <div class="section-title">组件设置</div>
          <!-- 未选择提示 -->
          <div class="empty-setting" v-if="!selectedComponent">
            <el-empty description="请在中间区域选择一个组件进行设置">
              <template #description>
                <span style="font-size: 20px;color: #999;">
                  请在中间区域选择一个组件进行设置
                </span>
              </template>
            </el-empty>
          </div>
          <!-- 组件设置表单 -->
          <div class="setting-card" v-else>
            <el-form :model="selectedComponent" label-width="100px" class="setting-form">
              <!-- 基础设置 -->
              <div class="setting-section">
                <div class="setting-section-title">基础设置</div>
                <el-form-item label="字段名称">
                  <el-input v-model="selectedComponent.field" placeholder="请输入字段名称" />
                </el-form-item>
                <el-form-item label="是否必填">
                  <el-switch v-model="selectedComponent.required" />
                </el-form-item>
                <el-form-item label="提示信息">
                  <el-input v-model="selectedComponent.placeholder" placeholder="请输入提示信息" />
                </el-form-item>
                <el-form-item label="默认值">
                  <template v-if="selectedComponent.type === 'radio'">
                    <el-select v-model="selectedComponent.defaultValue" placeholder="请选择默认值">
                      <el-option v-for="option in selectedComponent.options" :key="option.value" :label="option.label"
                        :value="option.value"></el-option>
                    </el-select>
                  </template>
                  <template v-if="selectedComponent.type === 'checkbox'">
                    <el-select v-model="selectedComponent.defaultValue" multiple placeholder="请选择默认值">
                      <el-option v-for="option in selectedComponent.options" :key="option.value" :label="option.label"
                        :value="option.value"></el-option>
                    </el-select>
                  </template>
                  <template v-if="selectedComponent.type === 'input' || selectedComponent.type === 'textarea'">
                    <el-input v-model="selectedComponent.defaultValue" placeholder="请输入默认值" />
                  </template>
                  <template v-if="selectedComponent.type === 'select'">
                    <el-select v-model="selectedComponent.defaultValue" :multiple="selectedComponent.multiple"
                      placeholder="请选择默认值">
                      <el-option v-for="option in selectedComponent.options" :key="option.value" :label="option.label"
                        :value="option.value"></el-option>
                    </el-select>
                  </template>
                </el-form-item>
              </div>
  
              <!-- 特有设置 -->
              <div class="setting-section"
                v-if="selectedComponent.type === 'radio' || selectedComponent.type === 'checkbox'">
                <div class="setting-section-title">选项设置</div>
                <div class="options-setting">
                  <div class="option-item" v-for="(option, optIndex) in selectedComponent.options" :key="optIndex">
                    <el-input v-model="option.label" placeholder="选项文本" class="option-label" />
                    <el-input v-model="option.value" placeholder="选项值" class="option-value" />
                    <el-icon class="delete-icon" @click.stop="deleteOption(selectedComponent, optIndex)" title="删除组件">
                      <ElIconDelete />
                    </el-icon>
                  </div>
                  <el-button type="text" icon="Plus" class="add-option-btn" @click="addOption(selectedComponent)">
                    添加选项
                  </el-button>
                </div>
                <el-form-item label="布局方式" v-if="selectedComponent.type === 'checkbox'">
                  <el-select v-model="selectedComponent.layout">
                    <el-option label="横向排列" value="horizontal"></el-option>
                    <el-option label="纵向排列" value="vertical"></el-option>
                  </el-select>
                </el-form-item>
              </div>
  
              <div class="setting-section" v-if="selectedComponent.type === 'input'">
                <div class="setting-section-title">输入设置</div>
                <el-form-item label="输入类型">
                  <el-select v-model="selectedComponent.inputType">
                    <el-option label="文本" value="text"></el-option>
                    <el-option label="数字" value="number"></el-option>
                    <el-option label="邮箱" value="email"></el-option>
                    <el-option label="手机号" value="tel"></el-option>
                    <el-option label="密码" value="password"></el-option>
                  </el-select>
                </el-form-item>
                <el-form-item label="最大长度">
                  <el-input v-model.number="selectedComponent.maxLength" type="number" />
                </el-form-item>
                <el-form-item label="是否只读">
                  <el-switch v-model="selectedComponent.readonly" />
                </el-form-item>
                <el-form-item label="是否禁用">
                  <el-switch v-model="selectedComponent.disabled" />
                </el-form-item>
              </div>
  
              <div class="setting-section" v-if="selectedComponent.type === 'textarea'">
                <div class="setting-section-title">文本域设置</div>
                <el-form-item label="最大长度">
                  <el-input v-model.number="selectedComponent.maxLength" type="number" />
                </el-form-item>
                <el-form-item label="输入框行数">
                  <el-input v-model.number="selectedComponent.rows" type="number" />
                </el-form-item>
                <el-form-item label="是否只读">
                  <el-switch v-model="selectedComponent.readonly" />
                </el-form-item>
                <el-form-item label="是否禁用">
                  <el-switch v-model="selectedComponent.disabled" />
                </el-form-item>
              </div>
  
              <div class="setting-section" v-if="selectedComponent.type === 'select'">
                <div class="setting-section-title">下拉设置</div>
                <div class="options-setting">
                  <div class="option-item" v-for="(option, optIndex) in selectedComponent.options" :key="optIndex">
                    <el-input v-model="option.label" placeholder="选项文本" class="option-label" />
                    <el-input v-model="option.value" placeholder="选项值" class="option-value" />
                    <el-button icon="Delete" size="mini" type="text"
                      @click="deleteOption(selectedComponent, optIndex)"></el-button>
                  </div>
                  <el-button type="text" icon="Plus" class="add-option-btn" @click="addOption(selectedComponent)">
                    添加选项
                  </el-button>
                </div>
                <el-form-item label="是否允许多选">
                  <el-switch v-model="selectedComponent.multiple" />
                </el-form-item>
                <el-form-item label="是否禁用">
                  <el-switch v-model="selectedComponent.disabled" />
                </el-form-item>
              </div>
  
              <!-- 高级设置 -->
              <div class="setting-section">
                <div class="setting-section-title">高级设置</div>
                <el-form-item label="组件备注">
                  <el-input v-model="selectedComponent.description" type="textarea" rows="2" placeholder="请输入组件备注" />
                </el-form-item>
              </div>
            </el-form>
          </div>
        </el-aside>
      </el-container>
      <!-- 4. 引用预览弹框组件 -->
      <FormPreviewDialog v-model="isPreviewOpen" :form-components="formComponents" :form-title="formTitle"
        :form-description="formDescription" @close="handlePreviewClose" />
    </div>
  </template>
  
  <script setup>
  import { ref, watch, nextTick } from 'vue';
  import { VueDraggableNext as draggable } from 'vue-draggable-next';
  // 引入独立的预览弹框组件
  import FormPreviewDialog from '../FormPreviewDialog/index.vue';
  
  
  // 表单基本信息
  const formTitle = ref('新表单');
  const formDescription = ref('');
  
  // 左侧组件库类型
  const componentTypes = ref([
    { type: 'radio', name: '单选题', icon: 'Radio', id: 1 },
    { type: 'checkbox', name: '多选题', icon: 'Checkbox', id: 2 },
    { type: 'input', name: '单行文本', icon: 'Input', id: 3 },
    { type: 'textarea', name: '多行文本', icon: 'AlignJustify', id: 4 },
    { type: 'select', name: '下拉选择', icon: 'ArrowDown', id: 5 }
  ]);
  
  // 中间表单组件列表
  const formComponents = ref([]);
  
  // 当前选中的组件ID
  const selectedComponentId = ref('');
  
  // 当前选中的组件
  const selectedComponent = ref(null);
  
  // 拖拽相关
  const drag = ref(false);
  const draggedComponent = ref(null);
  
  
  
  // 拖拽结束
  const handleDrop = (e) => {
    e.preventDefault();
    e.stopPropagation();
    // 前置校验：确保有拖拽的组件
    if (!draggedComponent.value) {
      console.warn("没有拖拽任何有效组件，操作终止");
      return;
    }
    // 表单非空，执行替换组件操作
    if (formComponents.value && formComponents.value.length > 0) {
      replaceComponent(draggedComponent.value.id);
    } else {
      // 直接添加
      addComponent(draggedComponent.value)
    }
  
  };
  
  /**
   * 添加一个新组件到表单中
   * @param {Object} component - 从组件库拖拽过来的原始组件数据
   * @param {number|null} targetIndex - 要插入的目标索引，如果为 null 则添加到末尾
   */
  const addComponent = (component, targetIndex = null) => {
    if (!component || !component.type) {
      console.error('addComponent: 无效的组件数据');
      return;
    }
  
    // 生成唯一ID (使用更简洁的方式)
    const id = Date.now() + Math.floor(Math.random() * 1000);
  
    // 定义基础配置
    const newComponent = {
      id,
      type: component.type,
      label: `${component.name}${formComponents.value.length + 1}`,
      field: `${component.type}_${id}`,
      required: false,
      placeholder: `请输入${component.name}`,
      description: '',
      defaultValue: component.type === 'checkbox' ? [] : '',
    };
  
    // 组件特有配置
    const componentConfigStrategies = {
      radio: () => ({
        options: [
          { label: '选项1', value: '1' },
          { label: '选项2', value: '2' },
        ],
      }),
      checkbox: () => ({
        options: [
          { label: '选项1', value: '1' },
          { label: '选项2', value: '2' },
        ],
        layout: 'vertical',
      }),
      input: () => ({
        inputType: 'text',
        maxLength: null,
        readonly: false,
        disabled: false,
      }),
      textarea: () => ({
        rows: 3,
        maxLength: null,
        readonly: false,
        disabled: false,
      }),
      select: () => ({
        options: [
          { label: '选项1', value: '1' },
          { label: '选项2', value: '2' },
        ],
        multiple: false,
        disabled: false,
      })
    }
  
    // 应用特定配置
    if (componentConfigStrategies[component.type]) {
      Object.assign(newComponent, componentConfigStrategies[component.type]());
    }
  
    // 插入到正确的位置
    if (targetIndex !== null && Number.isInteger(targetIndex) && targetIndex >= 0 && targetIndex <= formComponents.value.length) {
      formComponents.value.splice(targetIndex, 0, newComponent);
    } else {
      formComponents.value.push(newComponent);
    }
  
    console.log("addComponent: 组件已添加", newComponent);
  
    // 自动选中新添加的组件
    selectComponent(id);
  };
  
  
  const replaceComponent = async (targetComponentId) => {
    if (!draggedComponent.value) {
      console.warn('draggedComponent.value 为空');
      return;
    }
  
    // 等待 DOM 更新完成
    await nextTick();
  
    // 1. 查找目标 DOM 元素
    const targetItem = document.querySelector(`.form-components .component-item[id="${targetComponentId}"]`);
  
    if (!targetItem) {
      console.warn(`未找到 id 为 ${targetComponentId} 的 component-item`);
      addComponent(draggedComponent.value);
      draggedComponent.value = null;
      return;
    }
  
    // 2. 计算目标索引
    let targetIndex = 0;
    let currentEl = targetItem.previousElementSibling;
    while (currentEl) {
      // 只计算具有特定 class 的兄弟元素
      if (currentEl.classList.contains('form-component-item') || currentEl.classList.contains('component-item')) {
        targetIndex++;
      }
      currentEl = currentEl.previousElementSibling;
    }
  
    console.log(`replaceComponent: 找到目标元素，位置索引为: ${targetIndex}`);
  
    // 替换逻辑
    addComponent(draggedComponent.value, targetIndex);
    draggedComponent.value = null;
  
    // 5. 手动移除 DOM 占位符
    if (targetItem.parentNode) {
      targetItem.parentNode.removeChild(targetItem);
    }
  
    console.log('replaceComponent: 组件已替换，占位符已移除');
  };
  // 选择组件
  const selectComponent = (id) => {
    selectedComponentId.value = id;
    // 找到对应的组件
    const component = formComponents.value.find(item => item.id === id);
    selectedComponent.value = JSON.parse(JSON.stringify(component));
  
    // 监听选中组件变化
    watch(selectedComponent, (newVal) => {
      if (newVal && newVal.id) {
        const index = formComponents.value.findIndex(item => item.id === newVal.id);
        if (index !== -1) {
          formComponents.value[index] = { ...formComponents.value[index], ...newVal };
        }
      }
    }, { deep: true });
  };
  
  
  // 删除组件
  const deleteComponent = (index) => {
    formComponents.value.splice(index, 1);
    if (selectedComponent.value && selectedComponent.value.id === formComponents.value[index]?.id) {
      selectedComponentId.value = '';
      selectedComponent.value = null;
    }
  };
  
  // 删除
  const confirmDelete = (index) => {
    ElMessageBox.confirm(
      '此操作将删除该组件, 是否继续?',
      '提示',
      {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }
    ).then(() => {
      deleteComponent(index);
      ElMessage({
        type: 'success',
        message: '删除成功!'
      });
    }).catch(() => {
      ElMessage({
        type: 'info',
        message: '已取消删除'
      });
    });
  };
  
  
  
  const onDragStart = (event) => {
    console.log('🚀 左侧拖拽开始:', event);
    const draggedIndex = event.oldIndex;
    if (draggedIndex !== undefined && draggedIndex !== -1) {
      const draggComponent = componentTypes.value[draggedIndex];
      console.log('正在拖拽的组件:', draggComponent);
      draggedComponent.value = draggComponent;
    }
  };
  
  // 拖动组件开始
  const onComponentDragStart = (evt) => {
    console.log('组件拖拽开始:', evt);
  };
  
  // 拖拽结束时
  const onComponentDragEnd = (evt) => {
    console.log('组件拖拽结束，新顺序:', formComponents.value);
  };
  
  
  
  
  // 添加选项
  const addOption = (component) => {
    const optionCount = component.options.length + 1;
    component.options.push({
      label: `选项${optionCount}`,
      value: optionCount.toString()
    });
  };
  
  // 删除选项
  const deleteOption = (component, optIndex) => {
    component.options.splice(optIndex, 1);
  };
  
  // 响应式数据
  const isPreviewOpen = ref(false); 
  
  // 打开预览弹框
  const openPreview = () => {

    if (!formTitle.value.trim()) {
      ElMessage.warning('请先输入表单标题');
      return;
    }
    isPreviewOpen.value = true;
  };
  
  // 关闭预览弹框的回调
  const handlePreviewClose = () => {
    console.log('预览弹框已关闭');

  };
  
  // 保存表单
  const saveForm = () => {
    if (!formTitle.value.trim()) {
      ElMessage.error('表单标题不能为空');
      return;
    }
    
    const formData = {
      title: formTitle.value.trim(),
      description: formDescription.value.trim(),
      components: [...formComponents.value],
      createTime: new Date().toISOString()
    };
    console.log('保存的表单数据:', formData);
    ElMessage.success('表单保存成功');
  };
  </script>
  
  <style scoped>

  .form-builder {
    height: 100vh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  

  .header {
    background-color: #fff;
    color: #333;
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 60px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    border-bottom: 1px solid #ebeef5;
  }
  
  .header h1 {
    font-size: 18px;
    margin: 0;
    font-weight: 500;
  }

  .main-container {
    display: flex;
    flex: 1;
    overflow: hidden;
  }
  

  .left-aside {
    background-color: #f5f7fa;
    border-right: 1px solid #ebeef5;
    overflow-y: auto;
    padding: 20px;
  }
  
  .section-title {
    font-size: 16px;
    font-weight: 500;
    margin-bottom: 15px;
    color: #333;
  }
  
  .component-list {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
  }
  
  .component-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: calc(50% - 15px);
    padding: 15px 5px;
    background-color: white;
    border-radius: 4px;
    margin-bottom: 10px;
    cursor: move;
    transition: all 0.3s;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
  }
  
  .component-item:hover {
    background-color: #e8f4f8;
    transform: translateY(-2px);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  }
  
  .component-icon {
    font-size: 24px;
    margin-bottom: 8px;
    color: #1989fa;
  }
  
  .component-name {
    font-size: 14px;
    color: #666;
  }
  

  .middle-main {
    flex: 1;
    overflow-y: auto;
    padding: 20px;
    background-color: #fafafa;
  }
  
  .form-preview {
    background-color: white;
    border-radius: 8px;
    box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.05);
    padding: 30px;
    max-width: 800px;
    margin: 0 auto;
  }
  
  .form-title .title-input {
    font-size: 24px;
    font-weight: 500;
    text-align: center;
    border: none;
    padding: 10px 0;
    margin-bottom: 10px;
    color: #333;
  }
  
  .form-title .title-input:focus {
    outline: none;
    border-bottom: 1px solid #ebeef5;
  }
  
  .form-description {
    text-align: center;
    margin-bottom: 30px;
  }
  
  .form-description textarea {
    text-align: center;
    border: none;
    color: #666;
    resize: none;
  }
  
  .form-description textarea:focus {
    outline: none;
  }
  

  .form-components {
    margin-top: 20px;
    min-height: 200px;
  }
  
  .form-components .component-list {
    display: flex;
    flex-direction: column;
    gap: 15px;
  }
  
  .form-component-item {
    margin-bottom: 10px;
    padding: 30px;
    border: 1px solid #ebeef5;
    border-radius: 4px;
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    background-color: #fff;
    position: relative;
    cursor: grab;
  }
  
  .component-item-actions {
    position: absolute;
    top: 10px;
    right: 10px;
    display: flex;
    gap: 8px;
    opacity: 0;
    transition: opacity 0.3s ease;
    z-index: 10;
  }
  
  .form-component-item:hover .component-item-actions {
    opacity: 1;
  }
  
  .form-component-item:hover {
    border-color: #1989fa;
    background-color: #f0f9fb;
    box-shadow: 0 0 0 2px rgba(25, 137, 250, 0.1);
  }
  
  

  .drag-icon {
    color: #000;
    cursor: grab;
    font-size: 20px;
  }
  
  .drag-icon:active {
    cursor: grabbing;
  }
  

  .delete-icon {
    color: #000;
    cursor: pointer;
    font-size: 20px;
  }
  
  .delete-icon:hover {
    color: #000;
  }
  
  .form-component-item.active {
    border-color: #1989fa;
    background-color: #f0f9fb;
    box-shadow: 0 0 0 2px rgba(25, 137, 250, 0.1);
  }
  
  .component-preview {
    flex: 1;
  }
  
  .component-header {
    display: flex;
    align-items: center;
  }
  
  .component-index {
    color: #000;
    margin-right: 10px;
    font-size: 18px;
  }
  
  .component-content {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    justify-content: center;
  }
  

  .component-label-input {
    width: 100%;
    font-weight: 500;
    margin-bottom: 10px;
    border: none;
    padding: 5px 0;
    border-bottom: 1px solid transparent;
  }
  
  
  .component-label-input:focus {
    outline: none;
    border-bottom: 1px solid #1989fa;
  }
  
  .component-required {
    color: #f56c6c;
    margin-left: 5px;
  }
  
  .component-preview-content {
    width: 100%;
    margin-top: 10px;
    display: flex;
    align-items: center;
  }
  

  .option-list {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  
  .option-list-horizontal {
    display: flex;
    gap: 8px;
  }
  
  
  .option-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 5px 0;
  }
  
  .delete-option-btn {
    color: #f56c6c;
    opacity: 0;
    transition: all 0.3s;
  }
  
  .option-item:hover .delete-option-btn {
    opacity: 1;
  }
  
  .add-option-btn {
    margin-top: 10px;
    color: #1989fa;
    font-size: 14px;
  }
  

  .component-actions {
    display: flex;
    flex-direction: column;
    opacity: 0;
    transition: all 0.3s;
  }
  
  .form-component-item:hover .component-actions {
    opacity: 1;
  }
  
  .component-actions .el-button {
    color: #999;
    transition: all 0.3s;
  }
  
  .component-actions .el-button:hover {
    color: #1989fa;
  }
  

  .empty-state {
    text-align: center;
    padding: 50px 0;
    color: #999;
  }
  

  .right-aside {
    background-color: #f5f7fa;
    border-left: 1px solid #ebeef5;
    overflow-y: auto;
    padding: 20px;
  }
  
  .empty-setting {
    padding: 50px 0;
  }

  .setting-card {
    background-color: #fff;
    border-radius: 8px;
    box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.05);
    overflow: hidden;
  }
  

  .setting-form {
    padding: 20px;
  }

  .setting-section {
    margin-bottom: 20px;
    border-bottom: 1px solid #f0f0f0;
    padding-bottom: 15px;
  }
  
  .setting-section:last-child {
    border-bottom: none;
  }
  

  .setting-section-title {
    font-size: 15px;
    font-weight: 500;
    margin-bottom: 15px;
    color: #333;
    display: flex;
    align-items: center;
  }
  
  .setting-section-title::before {
    content: '';
    display: inline-block;
    width: 4px;
    height: 16px;
    background-color: #1989fa;
    border-radius: 2px;
    margin-right: 8px;
  }
  

  .options-setting {
    margin-top: 10px;
  }
  
  .option-label {
    flex: 1;
    margin-right: 10px;
  }
  
  .option-value {
    width: 100px;
    margin-right: 10px;
  }

  .ghost {
    opacity: 0.5;
    background-color: #e8f4f8;
    border: 2px dashed #1989fa;
  }
  
  .middle-main {

    :deep(.el-input__wrapper) {
      box-shadow: none !important;
      border-radius: 0;
      border: 0;
      padding: 0;

    }
  

    :deep(.el-input__inner) {
      padding: 10px;
      height: 50px;
      font-size: 22px;
    }
  

    :deep(.el-input__inner:hover) {
      box-shadow: 0 0 0 1px #ccc inset !important;
      border-radius: 4px !important;
      border: 0;
    }
  
    :deep(.el-input__inner.is-focused),
    :deep(.el-input__inner:focus) {
      box-shadow: 0 0 0 1px #ccc inset !important;
      border-radius: 4px !important;
      border: 0 !important;
    }
  
  
  
    :deep(.el-textarea__inner) {
      min-height: 120px;
      box-shadow: none !important;
      border: 0 !important;
      border-radius: 0 !important;
      padding: 10px !important;
      font-size: 22px;
    }

    :deep(.el-textarea__inner.is-focused),
    :deep(.el-textarea__inner:focus) {
      box-shadow: 0 0 0 1px #ccc inset !important;
      border-radius: 4px !important;
      border: 0 !important;
    }
  
    :deep(.el-textarea__inner:hover) {
      box-shadow: 0 0 0 1px #ccc inset !important;
      border-radius: 4px !important;
    }
  
  
  
  }
  
  
  
  
  
  /* 响应式调整 */
  @media (max-width: 1440px) {
    .left-aside {
      width: 280px;
    }
  
    .right-aside {
      width: 280px;
    }
  }
  </style>
  