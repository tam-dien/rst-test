.. file-id: 54352
.. generated: 2025-11-06T03:45:10.859761Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_72.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 480px

.. separator: 3

.. figure:: /images/fig_65.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. figure:: /images/fig_73.png
    :align: center
    :width: 75%

    Demo figure.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python

    print('hello')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. figure:: /images/fig_13.png
    :align: center
    :width: 50%

    Sample caption.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_10.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.

.. separator: 5

.. code-block:: bash

    echo hello
.. figure:: /images/fig_79.png
    :align: left
    :width: 120px

    Performance case.
.. code-block:: toml

    a = 1
b = 2
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_65.png
    :align: left
    :width: 120px

    Demo figure.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 1

.. admonition:: Important

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.

.. separator: 4

.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 75%
.. code-block:: yaml

    key: value
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
