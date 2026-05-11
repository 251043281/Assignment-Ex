library(tidyverse)
library(plotly)
library(htmlwidgets)

p1 <- bigclass %>% 
  ggplot(aes(x = age)) +
  geom_histogram(binwidth = 1, fill = '#0072B2', color = 'white') +
  labs(title = 'Distribution of Age', x = 'Age', y = 'Count') +
  theme_minimal() +
  theme(axis.title = element_text(size = 18), axis.text = element_text(size = 14), plot.background = element_rect(fill = 'white', color = NA))

widget <- ggplotly(p1)
saveWidget(widget, 'media/plots/age_hist.html', selfcontained = TRUE)
