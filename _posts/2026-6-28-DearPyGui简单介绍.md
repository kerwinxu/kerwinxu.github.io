---
layout: post
title: "DearPyGui简单介绍"
date: "2026-06-28"
categories: ["计算机语言", "python"]
---

视口标题不支持中文，会乱码，暂时不继续深究。

```python
import dearpygui.dearpygui as dpg

dpg.create_context()  # 创建上下文

with dpg.font_registry():  # 启动字体的注册
    with dpg.font("C:/Windows/Fonts/simsun.ttc", 16) as font: # 获取字体文件到font
        dpg.add_font_range_hint(dpg.mvFontRangeHint_Chinese_Full) # 添加中文字符集先是
        dpg.bind_font(font) # 绑定font的字体


def button_callback(sender, app_data, user_data):
    _name = dpg.get_value('name_input') # 取得文本框的输入
    print(f"按钮被点击！参数：{user_data}，输入姓名:{_name}")


with dpg.window(tag="主窗口", width=400, height=300):
    # tag表示id，
    dpg.add_text("欢迎使用DearPyGui！", tag="welcome_text")  # tag用于唯一标识组件
    dpg.add_button(
        label="点击我",
        callback=button_callback,
        user_data="自定义参数",
        width=100
    )
    dpg.add_input_text(label="姓名", tag="name_input")
    # 这里看看水平布局
    with dpg.group(label='水平', horizontal=True):
        dpg.add_text('水平')
        dpg.add_input_text(label='地址',tag='address_input',width=200)
        dpg.add_input_text(label='联系人',tag='contact_input', width=200)

dpg.create_viewport(title="DearPyGui中文显示", width=600, height=400) # 创建视口，这个不支持中文啊。
dpg.set_primary_window("主窗口", True) # True表示主窗口填充视口，
dpg.setup_dearpygui() # 初始化引擎
dpg.show_viewport() # 显示视口
dpg.start_dearpygui() # 启用主循环
dpg.destroy_context()  # 销毁上下文
```
