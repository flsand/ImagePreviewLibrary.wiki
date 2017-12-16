
/**

//设置图片加载
   if (NineGridView.getImageLoader() == null) {
            NineGridView.setImageLoader(new GlideImageLoader());
        }



 ArrayList<ImageInfo> imageInfo = new ArrayList<>();
                ImageInfo info = new ImageInfo();
                info.setThumbnailUrl(deatailsBean.getParam());
                info.setBigImageUrl(deatailsBean.getParam());
                imageInfo.add(info);
                Utils.toListString(imageInfo);
                Intent intent = new Intent(this, ImagePreviewActivity.class);
                Bundle bundle = new Bundle();
                bundle.putSerializable(ImagePreviewActivity.IMAGE_INFO, (Serializable) imageInfo);
                bundle.putInt(ImagePreviewActivity.CURRENT_ITEM, 0);
                intent.putExtras(bundle);
                startActivity(intent);

 图片缩放查看支持多张图片
 */

使用方法:
Add it in your root build.gradle at the end of repositories:

	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}Copy
Step 2. Add the dependency

	dependencies {
	        compile 'com.github.flsand:ImagePreviewLibrary:1.0.0'
	}

Version		Log	Status	
1.0.0