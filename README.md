# GAOLIB Blender 5

[![Blender 5 Supported](https://img.shields.io/badge/Blender-5.0+-orange.svg)](https://www.blender.org)
[![Updated by Somjitking](https://img.shields.io/badge/Updated%20by-Somjitking-blue.svg)](https://github.com/somjitking)

**GAOLIB Blender 5 Edition** - Comprehensive library management addon for Blender 5+ with embedded dependencies. Updated and enhanced for modern Blender workflows.

## 🚀 Key Updates by Somjitking

- **✅ Full Blender 5 Support**: Complete compatibility with Blender 5.0 and above
- **✅ Embedded Dependencies**: All required PySide6 and imageio libraries included - no external downloads needed
- **✅ Enhanced Stability**: Improved performance and reduced crashes in modern Blender versions
- **✅ Modernized Codebase**: Updated for current Blender Python API standards

## 📖 About GAOLIB

GAOLIB Copyright (C) 2022 GAO SHAN PICTURES is a comprehensive Blender add-on developed to manage a library of poses and animations. This tool helps you store and re-use animations, poses, and constraints across different Blender files.

Originally designed for Blender 4.5, this version has been **updated by Somjitking** for full Blender 5 compatibility with all dependencies included.

## ✨ Features

- **Pose Library Management**: Store and organize character poses efficiently
- **Animation Library**: Manage and reuse animation sequences across projects
- **Constraint Management**: Save and apply constraint setups
- **Cross-File Compatibility**: Transfer assets between different Blender files
- **User-Friendly Interface**: Intuitive UI inspired by Studio Library for Maya
- **Mirror Poses**: Option to paste or blend mirrored poses
- **Constraint Sets**: Dedicated constraint set items for complex rigging setups

## 🔄 Latest Updates for Blender 5

### New in v3.1.0 (Updated by Somjitking):
- **Full Blender 5.0+ Support**: Complete compatibility with the latest Blender version
- **Embedded Dependencies**: PySide6 and imageio libraries included - no separate installation required
- **Enhanced Stability**: Reduced crashes and improved performance
- **Modernized Codebase**: Updated for Blender 5 Python API standards

### Previous Features:
- Simplified 2-step item creation (click camera + save)
- Recursive display of items in central view
- Apply pose on double-click option
- Blend pose on wheel-click option
- Constraint set items for complex setups
- Mirror pose blending capabilities

## 🛠️ Installation

### Easy Installation (No External Downloads Needed)

1. **Download the GAOLIB Blender 5 zip package**
2. **Open Blender 5+**
3. **Go to** `Edit > Preferences > Add-ons`
4. **Click** `Install...` and select the downloaded zip file
5. **Enable** the add-on by checking the box next to "GAOLIB Blender 5"
6. **No dependency installation required** - everything is included!

### Verification

After installation, open the GAOLIB panel from the 3D Viewport (N-panel) to confirm everything is working properly.

## 🎯 Usage

### Basic Workflow

1. **Open GAOLIB Panel**: In the 3D Viewport, press `N` to open the sidebar and find GAOLIB
2. **Create Items**: 
   - Pose your character
   - Click the camera button 
   - Click Save to create a new library item
3. **Apply Poses**: 
   - Browse your library
   - Double-click to apply poses
   - Use wheel-click to blend poses

### Advanced Features

- **Constraint Sets**: Create and save complex constraint configurations
- **Mirroring**: Apply poses with mirroring options
- **Library Organization**: Categorize and search your pose library
- **Cross-File Transfer**: Export and import poses between projects

## 📁 File Structure

```
GAOLIB_Blender5/
├── __init__.py              # Main addon registration
├── _deps/                   # Embedded dependencies (PySide6, imageio)
│   └── site-packages/
│       └── PySide6/        # Complete Qt/PySide6 framework
├── LICENSE                  # License information
├── README.md               # This documentation
└── .gitignore              # Git exclusion rules
```

## 🔧 Technical Details

### Dependencies Included

- **PySide6 6.6.1**: Complete Qt framework for UI
- **imageio**: Image processing library
- **All required Qt components**: Full Qt6 framework with all modules

### Compatibility

- **Blender**: 5.0+ (fully tested and supported)
- **Python**: 3.10+ (Blender 5 embedded Python)
- **Operating Systems**: Windows, Linux, macOS

## ⚠️ Important Notes

### For Optimal Performance

- **Blender Administration**: On Windows, run Blender as Administrator for best file access permissions
- **Window Management**: Avoid resizing or moving Blender windows while GAOLIB is open to prevent freezes
- **Memory Usage**: Large pose libraries may require sufficient system memory

### Linux Users

For some Linux distributions, you may need to install:
```bash
sudo apt install libxcb-cursor0
```

## 🐛 Known Issues

- **Window Resizing**: Avoid resizing Blender windows while GAOLIB interface is active
- **Large Libraries**: Very large pose libraries may impact performance
- **File Permissions**: Ensure write permissions for library storage locations

## 🤝 Contributing

This version of GAOLIB has been updated and maintained by **Somjitking**. While this is primarily a maintained version rather than a full rewrite, suggestions and issues are welcome.

## 📄 License

GAOLIB is copyright (C) 2022 GAO SHAN PICTURES. This version has been updated for Blender 5 compatibility by Somjitking.

## 🙏 Acknowledgments

- Original GAOLIB development by GAO SHAN PICTURES
- UI design inspired by Studio Library for Maya
- Blender community for ongoing support and feedback
- Updated and maintained by Somjitking for Blender 5 compatibility

## 📞 Support

For issues related to **Blender 5 compatibility** or **embedded dependencies**, please check:

1. This README for installation instructions
2. Blender's console for error messages
3. GitHub issues for known problems

---

**Note**: This version specifically addresses Blender 5 compatibility and includes all necessary dependencies to simplify installation and improve stability compared to previous versions.