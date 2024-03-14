# 1.Read a text as secret and covert to binary then embedded , Extract the embedded text from the image


%Encoding the message

cover=imread('80.bmp');

%cover=rgb2gray(original);

[row,column]=size(cover);

L=256;

stego=cover;
 
message=input('Enter the message to be hidden: ','s');

len=strlength(message)*8; %Each character will take 8 bits so total number of bits in the message will be len

ascii=uint8(message); %ascii is a vector having the ascii value of each character

binary_separate=dec2bin(ascii,8); %binary_separate is an array having the decimal representation of each ascii value

binary_all=''; %binary_all will have the entire sequence of bits of the message

for i=1:strlength(message)

binary_all=append(binary_all,binary_separate(i,:));

end

 
count=1; %initializing count with 1
 
for i=1:row

for j=1:column

%for every character in the message

if count<=len

%Obtain the LSB of the grey level of the pixel

LSB=mod(cover(i,j),2);

%Convert the bit from the message to numeric form

a=str2double(binary_all(count));

 
%Perform XOR operation between the bit and the LSB

temp=double(xor(LSB,a));

%Change the bit of the stego image accordingly

stego(i,j)=cover(i,j)+temp;

count=count+1;

end

end
end
 
subplot(1,2,1);
imshow(cover);
title('Cover Image');
 
subplot(1,2,2);
imshow(stego);
title('Stego Image');
 
 
%%%%%%%%%%%%%%%%%%%%%%%%%
 
 
%Decoding the message

count=1;

message_in_bits='';
for i=1:row

for j=1:column

%For all the characters in the message

if count<=len
 
%Retrieve the LSB of the intensity level of the pixel

LSB=mod(stego(i,j),2);
 
%Append into message_in_bits to get bit sequence of message

message_in_bits=append(message_in_bits,num2str(LSB));
 
count=count+1;

end
end
end
 
%Converting the bit sequence into the original message

i=1;

original_message='';

while i<=len

%Take a set of 8 bits at a time

%Convert the set of bits to a decimal number

%Convert the decimal number which is the ascii value to its corresponding character

%Append the obtained character into the resultant string

original_message=append(original_message,char(bin2dec(message_in_bits(1,i:i+7))));

i=i+8;

end
 
disp(['The original message is: ',original_message]);
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
 

***
 
# 2.	Calculate the psnr for the stego image, do visual attack and histogram attack

% Calculate PSNR for the stego image

%psnr_value = psnr(stego, cover);

%disp(['PSNR for the stego image: ', num2str(psnr_value), ' dB']);
 
 % Convert images to double precision for calculations

originalImage = im2double(cover);

stegoImage = im2double(stego);

% Compute Mean Squared Error (MSE)
mse = sum(sum((originalImage - stegoImage) .^ 2)) / (numel(originalImage));

% Maximum pixel value (assuming 8-bit images)
maxPixelValue = 255;

% Calculate PSNR
psnr = 10 * log10((maxPixelValue ^ 2) / mse);

fprintf('Peak Signal-to-Noise Ratio (PSNR): %.2f dB\n', psnr);
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% Visual Attack: Display the cover image and the stego image side by side for visual inspection

figure;

subplot(1,2,1);

imshow(cover);
title('Cover Image');

subplot(1,2,2);

imshow(stego);

title('Stego Image');
 
% Histogram Attack: Display the histograms of cover and stego images for comparison
figure;

subplot(2,1,1);

imhist(cover);

title('Histogram of Cover Image');

subplot(2,1,2);

imhist(stego);

title('Histogram of Stego Image');

![image](https://github.com/archie-archana/stegnography/assets/140914702/4f2b6e1b-9b31-47eb-b064-ab60dc134dd5)

![image](https://github.com/archie-archana/stegnography/assets/140914702/6756ae9d-c15b-4d1e-a890-bb8c6e39ccd9)

![image](https://github.com/archie-archana/stegnography/assets/140914702/b58c3614-bf70-485e-a23c-07b1711a0732)

***

# 4.	https://wiki.bi0s.in/steganography/jsteg/



![image](https://github.com/archie-archana/stegnography/assets/140914702/9325999f-ac90-4c68-b392-d758a361c36e)

![image](https://github.com/archie-archana/stegnography/assets/140914702/59ba67d6-bd12-4e80-9fb1-d4c21311b8cf)

***

# 5.	Check the maximum payload jsteg can embed
### Maximum Payload (bits)=Total Number of Pixels×Color Depth×Embedding Rate

Assuming a cover image with dimensions of 800x600 pixels and a color depth of 24 bits (assuming RGB), and an embedding rate of 1%, the calculation would be as follows:

### Maximum Payload (bits)=126*126*3*24*0.01= 11,440 bits

![image](https://github.com/archie-archana/stegnography/assets/140914702/9cbd7870-1f6b-469e-94ba-9ec3d78170c6)

![image](https://github.com/archie-archana/stegnography/assets/140914702/a3f9b468-cc53-4863-9201-f121f4bd2590)

![image](https://github.com/archie-archana/stegnography/assets/140914702/9369bfe5-82ed-49f7-874e-a620204a9de2)

![image](https://github.com/archie-archana/stegnography/assets/140914702/8aded131-996f-497a-ba78-8e3b69fc9ef0)

