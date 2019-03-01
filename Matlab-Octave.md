* [Octave简要语法记录](http://jinpf.github.io/2016/04/19/Octave-Tutorial/)
* [Octave快速入门 ](http://blog.sina.com.cn/s/blog_61f013b80101ngga.html)

# `fix`
> Y = fix(X) 将 X 的每个元素朝零方向四舍五入为最近的整数。对于正方向的 X，fix 的行为与 floor 相同。对于负方向的 X，fix 的行为与 ceil 相同。

* https://ww2.mathworks.cn/help/matlab/ref/fix.html


# Array
## `repmat`
* https://ww2.mathworks.cn/help/matlab/ref/repmat.html


# Matrix
## filter
* [How can I filter the negative value?](https://cn.mathworks.com/matlabcentral/answers/36041-how-can-i-filter-the-negative-value)

```
   B = A.*(A>0);
   C = A.*(A>0)*100 + A.*(A<0);
```

* [Filtering a matrix with different rules for each columns](https://cn.mathworks.com/matlabcentral/answers/55944-filtering-a-matrix-with-different-rules-for-each-columns)

------

## unique
* https://cn.mathworks.com/help/matlab/ref/unique.html

## `squeeze`
* https://ww2.mathworks.cn/help/matlab/ref/squeeze.html

## boolean matrix to numeric
* [Convert logical values into numeric values](https://ww2.mathworks.cn/matlabcentral/answers/151414-convert-logical-values-into-numeric-values)



# script
## `pause`
* [Showing the figure window with octave](https://stackoverflow.com/questions/36504314/showing-the-figure-window-with-octave)
* [How Surface Plot Data Relates to a Colormap](https://cn.mathworks.com/help/matlab/creating_plots/how-surface-plot-data-relates-to-a-colormap.html)

## directory
* [MATLAB: Set current folder to script's locaton](https://stackoverflow.com/questions/15103440/matlab-set-current-folder-to-scripts-locaton)
```
cd(fileparts(mfilename('fullpath')))
```
* [Get path from running script](https://cn.mathworks.com/matlabcentral/answers/81148-get-path-from-running-script)


# Figure
## legend
* [Create Legend From Array](https://cn.mathworks.com/matlabcentral/answers/373771-create-legend-from-array)
```
 for iN = 1:nN
      legendCell{iN} = num2str(N(iN),'N=%-d');
 end
 legend(legendCell)
```


## color
* [How do I set a surf to one color (no gradient) in my matlab-plot?](https://stackoverflow.com/questions/492232/how-do-i-set-a-surf-to-one-color-no-gradient-in-my-matlab-plot)

## multiple figures
```
figure(1)
% plot
figure(2)
% plot
```

```
% plot
hold on
% plot
```

* [Plotting two 3D figures (mesh,surf) - set different parameters](https://cn.mathworks.com/matlabcentral/answers/33080-plotting-two-3d-figures-mesh-surf-set-different-parameters)

## plot
* https://cn.mathworks.com/help/matlab/ref/plot.html
* [Plotting and Graphics in Octave](https://mathblog.com/plotting-and-graphics-in-octave/)
* [Displaying Error Bars in GNU Octave](https://mathblog.com/displaying-error-bars-in-gnu-octave/)


* [请教MATLAB里如何在图里同时画出均值和标准差？](http://www.ilovematlab.cn/thread-64301-1-1.html)
* [Matlab绘制误差棒图（errorbar函数的使用](http://blog.sina.com.cn/s/blog_b0ecb51d0101b6u5.html)
* [Matlab中如何把均值和标准差画在一起](http://blog.sina.com.cn/s/blog_71152aa70101rk0d.html)
* [Change Bar Graph Legend Color?](https://www.mathworks.com/matlabcentral/answers/137221-change-bar-graph-legend-color)
* [How to add a legend for bar and line plot on one figure?](https://www.mathworks.com/matlabcentral/answers/245797-how-to-add-a-legend-for-bar-and-line-plot-on-one-figure)
* [Legend in a bar plot in Matlab](https://stackoverflow.com/questions/14697525/legend-in-a-bar-plot-in-matlab)

* [15.2.5 Multiple Plot Windows](https://www.gnu.org/software/octave/doc/v4.0.3/Multiple-Plot-Windows.html)

* [Displaying Mean and Covariance in GNUPlot](https://stackoverflow.com/questions/12681367/displaying-mean-and-covariance-in-gnuplot)


### annotations
* [15.2.3 Plot Annotations](https://www.gnu.org/software/octave/doc/interpreter/Plot-Annotations.html)

## histogram
* [Octave: Creating Two Histograms with Color Blending](https://stackoverflow.com/questions/14530944/octave-creating-two-histograms-with-color-blending)
* [Plotting multiple histograms in one figure](https://ww2.mathworks.cn/matlabcentral/answers/197264-plotting-multiple-histograms-in-one-figure)

```
h1 = 0.05 * randn(1, 10000);
h2 = 0.10 * randn(1, 10000);
h3 = 0.30 * randn(1, 10000);
[counts1, binCenters1] = hist(h1, 500);
[counts2, binCenters2] = hist(h2, 500);
[counts3, binCenters3] = hist(h3, 500);
plot(binCenters1, counts1, 'r-');
hold on;
plot(binCenters2, counts2, 'g-');
plot(binCenters3, counts3, 'b-');
grid on;
% Put up legend.
legend1 = sprintf('mu = %.3f', mean(h1));
legend2 = sprintf('mu = %.3f', mean(h2));
legend3 = sprintf('mu = %.3f', mean(h3));
legend({legend1, legend2, legend3});
```

## boxplot
* [[!] Statistics with Matlab](http://www.agnld.uni-potsdam.de/~marwan/matlab-tutorials/html/statistics.html)
* https://cn.mathworks.com/help/stats/boxplot.html


## axis
* [Matlab常用函数axes和axis](http://blog.csdn.net/q1302182594/article/details/8803774)

## tick
```
figure;
axes;
axis([0 100 0 1000])
set(gca,'XTick',0:20:100);
set(gca,'YTick',0:200:1000);
```

* [Matlab坐标轴间隔怎么设定](http://www.ilovematlab.cn/thread-53577-1-1.html)
* [Specify Axis Tick Values and Labels](https://cn.mathworks.com/help/matlab/creating_plots/change-tick-marks-and-tick-labels-of-graph-1.html)
* [How do I control axis tick labels, limits, and axes tick locations?](https://cn.mathworks.com/matlabcentral/answers/92565-how-do-i-control-axis-tick-labels-limits-and-axes-tick-locations)
* [Matlab设置网格线密度（坐标精度）](https://www.bbsmax.com/A/1O5EwZynz7/)
* [matlab 设置坐标轴的有效数字](http://www.cnblogs.com/zjgtan/archive/2013/03/23/2977292.html)
* [Matlab坐标修改 gca](http://blog.sina.com.cn/s/blog_531bb7630100y43v.html)

## errorbar
* https://cn.mathworks.com/help/matlab/ref/errorbar.html
* [How can I add standard error bars to individual points on a scatter plot with known standard deviation?](https://cn.mathworks.com/matlabcentral/answers/270083-how-can-i-add-standard-error-bars-to-individual-points-on-a-scatter-plot-with-known-standard-deviati)
* [How can I add error bars on a scatter plot using the calculated errors?](https://cn.mathworks.com/matlabcentral/answers/142424-how-can-i-add-error-bars-on-a-scatter-plot-using-the-calculated-errors)
* [How to plot an error bar plot with standard deviation values in MATLAB?](https://stackoverflow.com/questions/7879449/how-to-plot-an-error-bar-plot-with-standard-deviation-values-in-matlab)

### errorbar width
* http://cn.mathworks.com/help/matlab/ref/get.html
* [Matlab different linewith of marker and errorbar](https://stackoverflow.com/questions/38585755/matlab-different-linewith-of-marker-and-errorbar)
```
x = 0:pi/3:pi;
y = sin(x);
h=errorbar(x,y,e,'rx:')
hchildren = get(h,'children');
set(hchildren(1), 'LineWidth', 1, 'Color', 'b')
set(hchildren(2), 'LineWidth', 3, 'Color', 'g');
```

* [Adjust error bar width in Matlab](https://stackoverflow.com/questions/29008977/adjust-error-bar-width-in-matlab)
* [How do I change the width of the horizontal lines at top and bottom of error bars in my Errorbar plot?](https://cn.mathworks.com/matlabcentral/answers/100333-how-do-i-change-the-width-of-the-horizontal-lines-at-top-and-bottom-of-error-bars-in-my-errorbar-plo)
```
hf = figure;
X = 0:pi/10:pi;
Y = sin(X);
E = std(Y)*ones(size(X));
ha = errorbar(X,Y,E);
hb = get(ha,'children'); 
Xdata = get(hb(2),'Xdata');
temp = 4:3:length(Xdata);
temp(3:3:end) = [];
% xleft and xright contain the indices of the left and right
%  endpoints of the horizontal lines
xleft = temp; xright = temp+1;
% Increase line length by 0.2 units
Xdata(xleft) = Xdata(xleft) - .1;
Xdata(xright) = Xdata(xright) + .1;
set(hb(2),'Xdata',Xdata)
```


# IO
```
load <file>
```

* https://cn.mathworks.com/help/matlab/ref/load.html
* [14.1.3 Simple File I/O](https://www.gnu.org/software/octave/doc/interpreter/Simple-File-I_002fO.html)

```
print -deps foo.eps
% colorful eps
print -depsc test.eps
print -color -depsc test.eps
```

* [15.2.9 Printing and Saving Plots](https://www.gnu.org/software/octave/doc/interpreter/Printing-and-Saving-Plots.html)
* [How to save plots as colorful .eps in octave](https://stackoverflow.com/questions/20598761/how-to-save-plots-as-colorful-eps-in-octave/20607246)


## `save`
* [Change the file from .mat to .txt](https://superuser.com/questions/163718/change-the-file-from-mat-to-txt)
```
save('newfile.txt', 'var1, 'var2', ..., '-ascii')
```

* [How to convert a .mat file into tab separated .txt file?](https://ww2.mathworks.cn/matlabcentral/answers/179966-how-to-convert-a-mat-file-into-tab-separated-txt-file)
* [from .mat to .txt](https://ww2.mathworks.cn/matlabcentral/answers/8902-from-mat-to-txt)


# User Interactive Operations
* [MATLAB:交互式命令](http://blog.sina.com.cn/s/blog_4d66c6ca0100jgdp.html)
## output
* https://stackoverflow.com/questions/22010495/how-to-print-a-string-in-matlab
* https://cn.mathworks.com/help/matlab/ref/disp.html
* [matlab中 fprintf 和disp的用法](http://www.cnblogs.com/jameskun77/p/3223931.html)
* https://stackoverflow.com/questions/5895118/matlab-display-messages
* [Displaying text in the command window when running a program](https://cn.mathworks.com/matlabcentral/answers/5344-displaying-text-in-the-command-window-when-running-a-program)
* [How do I print (output) in Matlab?](https://dspguru.com/dsp/faqs/matlab/print-output-matlab/)
## `input`

```
prompt = 'Do you want more? Y/N [Y]: ';
str = input(prompt,'s');
if isempty(str)
    str = 'Y';
end
```

* https://cn.mathworks.com/help/matlab/ref/input.html
* [how do i code this - ask for input but default to preset value if required.](https://cn.mathworks.com/matlabcentral/newsreader/view_thread/42767)

# escape characters

E.g. escape "'":

```
xlabel_name = input('Please enter xlabel (default is ''samples''):', 's');
```

# Statistical

* [26.2 Basic Statistical Functions](https://www.gnu.org/software/octave/doc/v4.0.3/Basic-Statistical-Functions.html)
* [26.1 Descriptive Statistics](https://www.gnu.org/software/octave/doc/v4.0.3/Descriptive-Statistics.html)
* [prctile](https://cn.mathworks.com/help/stats/prctile.html)

* [Mean value of multiple columns](https://stackoverflow.com/questions/17544517/mean-value-of-multiple-columns)


# self-defined function
## default arguments
* [Default Arguments in Matlab](https://stackoverflow.com/questions/795823/default-arguments-in-matlab)
```
function f(arg1,arg2,arg3)

  if nargin < 3
    arg3 =   'some default'
  end

end
```

# string
## `sprintf`
* https://cn.mathworks.com/help/matlab/matlab_prog/formatting-strings.html