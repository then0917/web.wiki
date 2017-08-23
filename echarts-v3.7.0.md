### v3.7.0
之富文本标签。
新特性：
* 能够定制文本块整体的样式（如背景、边框、阴影等）、位置、旋转等。
* 能够对文本块中个别片段定义样式（如颜色、字体、高宽、背景、阴影等）、对齐方式等。
* 能够在文本中使用图片做小图标或者背景。
* 特定组合以上的规则，可以做出简单表格、分割线等效果。
* 文本样式相关的配置项

### echarts 提供了丰富的文本标签配置项，包括：

字体基本样式设置：fontStyle、fontWeight、fontSize、fontFamily。
* 文字颜色：color。
* 文字描边：textBorderColor、textBorderWidth。
* 文字阴影：textShadowColor、textShadowBlur、textShadowOffsetX、textShadowOffsetY。
* 文本块或文本片段大小：lineHeight、width、height、padding。
* 文本块或文本片段的对齐：align、verticalAlign。
* 文本块或文本片段的边框、背景（颜色或图片）：backgroundColor、borderColor、borderWidth、borderRadius。
* 文本块或文本片段的阴影：shadowColor、shadowBlur、shadowOffsetX、shadowOffsetY。
* 文本块的位置和旋转：position、distance、rotate。

可以在各处的 rich 属性中定义文本片段样式。例如 series-bar.label.normal.rich
>注意：如果不定义 rich，不能指定文字块的 width 和 height。

### 重点关注的是哪些属性上可以使用？
1. title
   * title.textStyle.rich 
   * title.subtextStyle.rich
2. legend
   * legend.textStyle.rich
3. xAxis yAxis radiusAxis angleAxis radar
   * xAxis.nameTextStyle.rich
   * xAxis.axisLabel.rich
   * xAxis.data[i].textStyle.rich

   * yAxis.nameTextStyle.rich
   * yAxis.axisLabel.rich
   * yAxis.data[i].textStyle.rich

   * radiusAxis.nameTextStyle.rich
   * radiusAxis.axisLabel.rich
   * radiusAxis.data[i].textStyle.rich

   * angleAxis.axisLabel.rich
   * angleAxis.data[i].textStyle.rich

   * radar.name.rich 
   * radar.axisLabel.rich
   
4. geo
   * geo.label.normal.rich
   * geo.label.emphasis.rich
   * geo.regions[i].label.normal.rich
   * geo.regions[i].label.emphasis.rich

5. parallel
   * parallel.parallelAxisDefault.nameTextStyle.rich
   * parallel.parallelAxisDefault.axisLabel.rich
   * parallel.parallelAxisDefault.data[i].textStyle.rich
   * parallelAxis.nameTextStyle.rich

   * parallelAxis.axisLabel.rich
   * parallelAxis.data[i].textStyle.rich

   * singleAxis.nameTextStyle.rich
   * singleAxis.axisLabel.rich
   * singleAxis.data[i].textStyle.rich
   
   * timeline.label.normal.rich
   * timeline.label.emphasis.rich
   * calendar.dayLabel.rich
   * calendar.monthLabel.rich
   * calendar.yearLabel.rich
6. series
   * series[i]-line.label.normal.rich
   * series[i]-line.label.emphasis.rich
   * series[i]-line.data[i].label.normal.rich
   * series[i]-line.data[i].label.emphasis.rich
   * series[i]-line.markPoint.label.normal.rich
   * series[i]-line.markPoint.label.emphasis.rich
   * series[i]-line.markPoint.data[i].label.normal.rich
   * series[i]-line.markPoint.data[i].label.emphasis.rich
   * series[i]-line.markArea.label.normal.rich
   * series[i]-line.markArea.label.emphasis.rich
   * series[i]-line.markArea.data.0.label.normal.rich
   * series[i]-line.markArea.data.0.label.emphasis.rich
   * series[i]-bar.label.normal.rich
   * series[i]-bar.label.emphasis.rich
   * ...
   * series[i]-scatter.label.normal.rich
   * ...
   * series[i]-effectScatter.label.normal.rich
   * ...
   * series[i]-radar.label.normal.rich
   *  ...
   * series[i]-treemap.levels[i].label.normal.rich
   * series[i]-treemap.levels[i].label.emphasis.rich
   * series[i]-treemap.label.normal.rich
   * series[i]-treemap.upperLabel.normal.rich
   * series[i]-treemap.breadcrumb.itemStyle.normal.textStyle.rich
   * series[i]-treemap.data[i].label.normal.rich
   * 


   
   
   

   
   



   
   
   



