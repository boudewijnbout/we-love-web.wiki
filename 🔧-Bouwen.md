Ik begon met de bouwfase binnen dit project door de git repository te clonen en hierin een basis `NextJS` project op te zetten, zodat ik een leeg project had waarin ik kon gaan bouwen aan de hand van de verschillende job stories.

Voordat ik begon met het bouwen van mijn componenten voegde ik twee css bestanden toe aan mijn project: theme.css en main.css. In het theme bestand plaatste ik alle kleuren die ik in de applicatie meerdere malen zou gaan gebruiken. In het main bestand plaatste ik alle css die voor de hele applicatie gold, op deze manier hoefde ik heel veel css maar een keer te schrijven.

## 🏠 Overzichtspagina

Ik begon met het bouwen van de overzichtspagina, hier kwamen wel gelijk een aantal extra taken bij, omdat de homepagina volledig bestaat uit verschillende componenten. Om de homepagina te bouwen moest ik dus eerst alle verschillende componenten bouwen, zoals: `regularArticle`, `mainInfoArticle` en `mainArticle`. Toen ik deze eenmaal had gebouwd kon ik deze componenten gemakkelijk gebruiken op de overzichtspagina en was de overzichtspagina klaar.

Zie hieronder een stukje code van het `regularArticle` component:

```js
export default function regularArticle({
	title,
	slug,
	image,
	readTime,
	authorImage,
	authorName,
}) {
	return (
		<>
		<Link href={`/article/${slug}`}>
			<article className={styles.article}>

				{/* Author information */}
				<div className={styles.authorInfo}>
					<picture>
						<Image src={authorImage} alt="" width={175} height={175} />
					</picture>
					<p className={rubik.className}>{authorName}</p>
					<p className={cx(rubik.className, styles.p)}>{readTime} min</p>
				</div>

				{/* Article title */}
				<div className={styles.articleTitle}>
					<h3 className={dDicapslock.className}>{title}</h3>
				</div>

				{/* Article thumbnail image */}
				<picture className={styles.articleThumbnail}>
					<Image
					src={image}
					alt=""
					fill
					sizes="(min-width: 31.25rem) 50vw, 33vw"
					quality={60}
					/>
				</picture>
			</article>
		</Link>
		</>
	);
}
```