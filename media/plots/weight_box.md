p3 <- bigclass %>% 
  ggplot(aes(x = sex, y = weight, fill = sex)) +
  geom_boxplot() +
  scale_fill_manual(values = c('F' = '#009E73', 'M' = '#CC79A7')) +
  labs(title = 'Weight Distribution by Sex', x = 'Sex', y = 'Weight') +
  theme_minimal() +
  theme(axis.title = element_text(size = 18), axis.text = element_text(size = 14), plot.background = element_rect(fill = 'white', color = NA))

widget <- ggplotly(p3)
saveWidget(widget, 'media/plots/weight_box.html', selfcontained = TRUE)
