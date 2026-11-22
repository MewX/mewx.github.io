---
ref: 2014-07-28-hello-world
lang: zh
translation_type: ai
translation_model: "Gemini"
translation_date: 2026-11-22
title: "你好，世界！"
subtitle: "只是一篇普普通通的 'hello world' 测试文章！"
---
　　你好，世界！
　　  
　　第一次博客测试
　　

| 名称 | 描述                 |
| ------------- | ----------- |
| 帮助      | ~~显示~~帮助窗口。 |
| 关闭     | _关闭_ 一个窗口     |

| 左对齐        | 居中对齐        | 右对齐 |
| :------------ |:---------------:| -----:|
| 第 3 列是     | 一些啰嗦的文字   | $1600 |
| 第 2 列是     | 居中对齐        |   $12 |
| 斑马条纹      | 非常整齐        |    $1 |

<!-- more --><br>

* 第二次博客测试

<br>
**代码** *在这里*
<br>

```c
    #include <stdio.h>
    #include <math.h>

    int main( )
    {
        double a, d, x = 0.0, y = 0.0, temp = 0.0;
        int n, i;
        scanf( "%lf%lf%d", &a, &d, &n );

        for( i = 0; i < n; i ++ ) {
            // temp += d;
            // if( temp > 4.0 * a ) temp = fmod( temp, 4.0 * a );
            temp = fmod( temp + d, 4.0 * a );

            if( temp < a ) {
                x = temp;
                y = 0.0;
            }
            else if( temp < a + a ) {
                x = a;
                y = temp - a;
            }
            else if( temp < a + a + a ) {
                x = a - ( temp - a - a );
                y = a;
            }
            else {
                x = 0.0;
                y = a - ( temp - a - a - a );
            }
            printf( "%.10lf %.10lf\n", x, y );
        }

        return 0;
    }
```

代码结束
