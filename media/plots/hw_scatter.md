p4 <- bigclass %>% 
  ggplot(aes(x = height, y = weight, color = sex)) +
  geom_point(size = 3) +
  scale_color_manual(values = c('F' = '#D55E00', 'M' = '#0072B2')) +
  labs(title = 'Height vs. Weight', x = 'Height', y = 'Weight') +
  theme_minimal() +
  theme(axis.title = element_text(size = 18), axis.text = element_text(size = 14), plot.background = element_rect(fill = 'white', color = NA))

widget <- ggplotly(p4)
saveWidget(widget, 'media/plots/hw_scatter.html', selfcontained = TRUE)
