import cv2
img = cv2.imread('photos/2.jpg')
cv2.imshow('cat', img)
#gray
gray= cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
cv2.imshow('gray', gray)
#resize
resize = cv2.resize(img ,(900, 600))
cv2.imshow('resize', resize)
#face-detect
haar_cascade = cv2.CascadeClassifier('haar_face.xml')
faces_rect = haar_cascade.detectMultiScale(resize, scaleFactor = 1.1, minNeighbors = 1)
print(f'number of faces found = {len(faces_rect)}')

# draw rectangle
for(x,y,w,h)in faces_rect:
    cv2.rectangle(resize, (x, y), (x+w,y+h), (0,255,0),thickness=1)
    cv2.imshow('detect-faces', resize)


cv2.waitKey(0)
