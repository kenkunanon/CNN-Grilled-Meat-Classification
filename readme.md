โปรเจกต์นี้คือการพัฒนาระบบ AI เพื่อคัดแยกระดับความสุกของเนื้อย่างออกเป็น 3 ระดับ ได้แก่:
-Undercooked (ดิบ) 
-Well-Cooked (สุกกำลังดี) 
-Overcooked (ไหม้)
โดยใช้สถาปัตยกรรม Convolutional Neural Network (CNN) ประกอบด้วย 3 Conv2D Layers พร้อม MaxPooling2D, Flatten และ Dense (Softmax)