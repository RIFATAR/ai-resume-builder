# ai-resume-builder
Interactive resume/CV builder with live preview and PDF export. Built with React, TypeScript, and multiple customizable templates.

## 📸 Preview

![Resume Builder Preview](./Resume Builder Preview.png)

> **Note:** Replace `Your_Name_Resume.pdf` with an actual screenshot image file (e.g., `preview.png`) for better display.

## ✨ Features

- **Live Preview**: See your resume update in real-time as you edit
- **PDF Export**: Download your resume as a professional PDF
- **Multiple Templates**: Choose from Modern, Classic, and Creative designs
- **Customizable**: 
  - Adjust font styles and sizes
  - Show/hide sections
  - Reorder sections
  - Custom colors and styling
- **Section Management**:
  - Professional Summary
  - Technical Skills
  - Work Experience
  - Education
  - Projects
  - Awards & Certifications
  - Languages

## 🚀 Technologies Used

- **Frontend**: React, TypeScript
- **Styling**: CSS Modules
- **PDF Generation**: html2canvas / jsPDF
- **State Management**: React Hooks

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/RIFATAR/ai-resume-builder.git

# Navigate to the project directory
cd ai-resume-builder

# Install dependencies
npm install

# Run the development server
npm start
```

## 🎯 Usage

1. Open the application in your browser
2. Fill in your personal information
3. Select your preferred template (Modern, Classic, or Creative)
4. Customize the appearance using the settings panel
5. Toggle section visibility as needed
6. Click "Download PDF" to export your resume

## 📝 Project Structure

```
ai-resume-builder/
├── src/
│   ├── components/
│   │   ├── ModernTemplate.tsx
│   │   ├── ClassicTemplate.tsx
│   │   └── CreativeTemplate.tsx
│   ├── data/
│   │   └── initialData.ts
│   ├── App.tsx
│   ├── index.tsx
│   └── types.ts
├── public/
├── package.json
└── README.md
```

## 🐛 Known Issues

- **PDF Export Mismatch**: The exported PDF may not exactly match the live preview due to CSS rendering differences. Working on improvements to ensure pixel-perfect exports.

## 🔧 Planned Improvements

- [ ] Fix PDF export to match preview exactly
- [ ] Add more template options
- [ ] Implement auto-save functionality
- [ ] Add export to Word format
- [ ] Multi-language support
- [ ] Dark mode

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**RIFATAR**
- GitHub: [@RIFATAR](https://github.com/RIFATAR)

## 🙏 Acknowledgments

- Built with Google AI Studio
- Inspired by modern resume builders
- Thanks to the React and TypeScript communities
