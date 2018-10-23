Bright colors can be excluded manually by the following:

```$exclude = [ 
    'hue' => [ 'min' => 50, 'max' => 135 ],
    'sat' => [ 'min' => 75, 'max' => 75 ],
   ]; //bright yellow, bright green, bright blue.
```
and 

```if (
    $this->opts['exclude']
    && ( $hue >= $exclude['hue']['min'] && $hue <= $exclude['hue']['max'] )
    && ( $sat >= $exclude['sat']['min'] && $sat <= $exclude['sat']['max'] )
)
{
    continue;
}
```
