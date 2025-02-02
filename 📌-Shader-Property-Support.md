# 🎨 Shader Property Support

## 🔹 Overview
Unity UI Material Modifier allows you to modify **Shader Properties** dynamically without modifying the shader itself. This page explains the **supported shader property types** and how to use them correctly.

## 📌 Supported Shader Property Types
The following types of shader properties can be modified:

| **Type**     | **Example Name** | **Description** |
|-------------|----------------|----------------|
| `Float`     | `_Saturation`   | Controls saturation level |
| `Int`       | `_Mode`         | Defines shader mode selection |
| `Color`     | `_Color`        | Adjusts the color tint |
| `Vector4`   | `_Offset`       | Controls texture UV offset |

---

## 🔹 **Using Float Properties**
Float properties are used for **continuous values**, such as opacity, contrast, or blur strength.

### **🛠 Example Shader Property (Float)**
```hlsl
_Saturation ("Saturation", Range(0, 2)) = 1
```
### **🔹 Setting Float in Code**
```csharp
UIMaterialModifier.SetFloat("_Saturation", 1.5f);
```

---
[📦 Installation](https://github.com/dennis112999/Unity-UI-Material-Modifier/wiki/%F0%9F%93%A6-Installation) | 
[🚀 Getting Started](https://github.com/dennis112999/Unity-UI-Material-Modifier/wiki/%F0%9F%9A%80-Getting-Started) | 
[🛠 API Reference](https://github.com/dennis112999/Unity-UI-Material-Modifier/wiki/%F0%9F%9B%A0-API-Reference)