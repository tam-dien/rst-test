.. file-id: 5987
.. generated: 2025-11-06T03:45:02.039507Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 75%

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 240px
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python

    print('hello')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 4

.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 5

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python

    print('hello')
.. code-block:: bash

    echo hello

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 50%
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: yaml

    key: value

.. separator: 8

.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 75%
.. figure:: /images/fig_47.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 75%
.. figure:: /images/fig_12.png
    :align: center
    :width: 120px

    Test only.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: bash

