# Japanese_handwritten_character_recognition-Group-1-Sem-VII-KE-
The Japanese Handwritten Character Recognition project is an intelligent system designed to accurately identify both modern and historical Japanese scripts. Developed by Group 1, it leverages deep learning to provide a practical tool for language learners and cultural preservation.

The system supports four character sets: Hiragana, Katakana, Kanji, and the historical Kuzushiji. Its core is a Convolutional Neural Network (CNN) trained on the ETL and KMNIST datasets. Each script has a dedicated model, achieving robust accuracy through careful preprocessing, augmentation, and optimization strategies. These models are saved for desktop use and can be converted to CoreML for iOS deployment, ensuring cross-platform functionality.

A user-friendly Tkinter-based GUI allows for interactive recognition. Users draw characters on a canvas with features like adjustable brush size, undo/redo, and grid guidance. The system provides real-time predictions, displaying the top-five results with confidence scores upon stroke completion. The interface is fully bilingual (English and Japanese), making it accessible to a wide audience.

Built with a modular architecture, the project separates data handling, model training, and application layers for maintainability and future expansion. Despite challenges like long training times and data variability, solutions like checkpointing and data augmentation were successfully implemented. Future enhancements could include expanded character support, advanced model architectures like transformers, and web or mobile deployment via Flask or TensorFlow Lite.

This project stands as a complete, end-to-end solution that effectively bridges artificial intelligence with user-centric design for educational and cultural applications.
