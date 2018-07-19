Or the client doesn't want webpack...

Simple, go to `gulp/common/scripts.js` and tweak as follows:

```js
const gulp = require('gulp')
const concat = require('gulp-concat')

gulp.task('vendor:scripts', () =>
  gulp.src([
	// You'll have to include your dependencies manually here and restart the server
	// too manual? Boring? well there's webpack for that but you don't want that, lol
    'node_modules/jquery/dist/jquery.js',
  ])
    .pipe(concat('vendors.js'))
    .pipe(gulp.dest('dist/assets/js'))
)

gulp.task('custom:scripts', () =>
  gulp.src('src/assets/js/**/*.js')
    .pipe(concat('custom.js'))
    .pipe(gulp.dest('dist/assets/js'))
)

gulp.task('scripts', gulp.series('vendor:scripts', 'custom:scripts'))
```