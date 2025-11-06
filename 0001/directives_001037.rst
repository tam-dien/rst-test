.. file-id: 1037
.. generated: 2025-11-06T03:45:01.216281Z

Directive Stress Suite
======================

.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')

.. separator: 1

.. figure:: /images/fig_28.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. code-block:: yaml

    key: value
.. figure:: /images/fig_37.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 50%

.. separator: 3

.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_57.png
    :align: right
    :width: 240px

    Sample caption.
.. figure:: /images/fig_70.png
    :align: left
    :width: 50%

    Demo figure.
.. figure:: /images/fig_95.png
    :align: left
    :width: 120px

    Sample caption.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 480px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_66.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. code-block:: toml

    a = 1
b = 2

.. separator: 4

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 75%
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.

.. separator: 10

.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_18.png
    :align: right
    :width: 50%

    Caption with *emphasis*.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 50%
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
